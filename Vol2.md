本文档规范嵌入式C语言设计
第二册（针对架构的规范）
本册针对架构行为进行规范


适用范围：裸机（无RTOS）

0:核心思想

本规范的核心理念为：万物皆内存
（因为不是linux那种os所以没有统一的接口，所以说一般用内存表示外设、配置与运行状态）

第一原则：层级单向流通性

正确示例：
typedef struct {
    PomodoroDevices devices;
    Preferences prefs;
    NavigationState navigation;
    CountdownState countdown;
    Button button;
    ServiceState service;
    DisplayState display;
} Pomodoro;

void Pomodoro_Service(Pomodoro *const app)
{

    OLED_Service(app->devices.display); 
    uint32_t now = *app->devices.tick5ms;
........



以及typedef struct OLED {
    const uint8_t address;       /* 7 位 I2C 地址。 */
    volatile uint8_t status;     /* DMA 回调写入 OLED_STATUS；发送期间为 OLED_BUSY。 */
    uint8_t autoFlush;           /* 1：每帧完成后继续发送整屏。 */
    uint8_t exchangeBuffer;      /* 绘图端提交的新画面，Service 消费后清零。 */
    uint8_t phase;               /* 驱动内部状态，仅 Service 改写。 */
    uint8_t contrast;            /* 此实例下一帧采用的对比度。 */
    oledBuffer *frontBuffer;     /* DMA 正在发送或待发送的完整画面；绘图端不得写。 */
    oledBuffer *backBuffer;      /* 绘图端写入的画面；只在主循环中访问。 */
    /* 平台层负责提交整个数据流；OLED_OK 只表示 DMA 已启动。 */
    OLED_STATUS (*transmit)(struct OLED *self, uint8_t *data, uint16_t length);
    /* 平台层在 DMA/I2C 完成后调用；驱动只在这里记录最终状态。 */
    void (*transmitCallBack)(struct OLED *self, OLED_STATUS result);
} OLED;




在业务层需要调用组件层的时候，需要使得业务层拥有（或使用指针）访问组件层

（在简单业务时不需要op表，业务独占组件的时候也不需要使用指针访问而是直接聚合，后面会有相关规范）
OLED_Service(app->devices.display); 即为正确操作

错误操作：
/* OLED.c：组件层 */
#include "Pomodoro.h"  /* 错误：组件层依赖具体业务层 */

extern Pomodoro g_Pomodoro;

void OLED_Service(OLED *const oled)
{
    /* 错误：通过业务对象获取时基 */
    uint32_t now = *g_Pomodoro.devices.tick5ms;

    /* 使用 now 处理显示刷新…… */
}
错误操作：
/* Pomodoro.c：业务层 */
extern I2C_HandleTypeDef hi2c1;

void Pomodoro_Service(Pomodoro *const app)
{
    /* 业务流程…… */

    /* 错误：业务层直接处理设备地址、通信协议和底层传输 */
    uint8_t command[] = {0x00, 0xAE};

    HAL_I2C_Master_Transmit(
        &hi2c1,
        0x3C << 1,
        command,
        sizeof(command),
        100
    );
}


本规则并不绝对，例如上电时的bootloader，我们准许如下操作增加可读性降低复杂度

/* 显示启动模式并观察 1 秒；期间有新的 EC11 事件则返回正常程序。 */
void enterBootloader(void)
{
    oled_clearBuffer(&g_oled);
    oled_setString(&g_oled, 0u, "bootloader mode", 15u);
    oled_Flush(&g_oled);
    ........
    
因为bootloader为末端模块，上电只检查一次，故准许它直接耦合g_oled，也不用为它准备struct
此时去除抽象面向过程即可



第二原则 模块闭合原则

本原则类似第一原则，不过第一原则重点是单向流通，而第二原则针对的是模块之间的互相访问

访问者在其自身struct内部必须持有指针，用指针访问内容，而不是在内容外维护无所谓的影子变量
当然，此时如果访问者直接拥有变量（也就是直接被聚合），那么直接访问拥有的变量也是准许的


错误示例
typedef struct LocalShellDaemon
{
    uint8_t networkAvailable;
    uint8_t keyboardAvailable;
    uint16_t delayBeginTick;
} LocalShellDaemon;



void LocalShellDaemon_Process(
    LocalShellDaemon *self,
    struct LocalShell *shell)
{
.....
    const uint8_t keyboardAvailable =
        usbHostKeyboardAvailable;
......


正确示例
typedef struct LocalShellDaemon
{
    uint8_t* networkAvailable;
    uint8_t* keyboardAvailable;
    uint16_t delayBeginTick;
} LocalShellDaemon;
(其实delayBeginTick也是一种影子变量，不过它有意义）




第三原则 适度抽象原则

针对末端业务层（或者任何末端模块）都可以进行面向过程编程
正确示例


void press(Pomodoro *const app, Gesture gesture)
//懒得做函数指针表了，直接case展开面向过程
{
    NavigationState *const nav = &app->navigation;
    CountdownState *const timer = &app->countdown;
    if (gesture == NO_CLICK) return;
    uint8_t back = gesture == BACK;
    switch (nav->page) {
    case HOME:
        if (nav->selectedPreset == app->prefs.presets.count) {
            if (!back) {
                nav->page = SETTINGS;
                nav->selectedSetting = BRIGHTNESS;
            }
        } else {
            nav->editor.editingBreak = 0;
            nav->page = back ? EDIT_PRESET : PREVIEW;
        }
        break;
    case PREVIEW:
        if (back) nav->page = HOME;
        else {
            nav->page = TIMER;
            timer->inBreak = timer->paused = 0;
            timer->remainingTicks = app->prefs.presets.items[nav->selectedPreset].focusMinutes *
                                    POMODORO_TICKS_PER_MINUTE;
        }
        break;
    case TIMER:
        if (back) nav->page = PREVIEW;
        else timer->paused = !timer->paused;
        break;
        
        
        
如注释所言，一个可以二次开发的图像库，可能抽象出“Panel”“Event”等内容，之后使用指针实现多态

但是press对于Pomodoro业务层已经是末端业务，故我们准许这种屎山代码临时在项目中存活而不是进行抽象






全局变量/代码位置规范和示例

A：BSP层
全部归属到BSP文件夹中，init函数一般void返回值，参数也为void
至于一般BSP_I2CTransmit这种函数，根据项目和硬件实际行为设计参数

函数名一般带有BSP前缀

B：组件层

一般一个组件开一个文件夹

组件内容要求上面提过的几个原则
之后写好的struct需要绑定BSP层的一些函数
.
├── buzzer
│   ├── buzzer.c
│   ├── buzzer_ch32.c
│   └── buzzer.h
├── EC11
│   ├── EC11.c
│   ├── EC11_ch32.c
│   └── EC11.h
└── oled
    ├── oled.c
    ├── oled_ch32.c
    ├── oled_ch32.h
    ├── oledConst.h
    └── oled.h
需要有如下结构

oled.h的内容如下，对应c文件实现内容，此处就不给出了

typedef struct oledBuffer {
    uint8_t padding[3];
    uint8_t commandByte;
    uint8_t oledData[OLED_BUFFER_SIZE] __attribute__((aligned(4)));
} oledBuffer;

typedef struct OLED {
    const uint8_t address; 
    volatile uint8_t status; 
    uint8_t autoFlush; 
    
    .........
    
OLED_STATUS oled_Init(OLED *self);
OLED_STATUS oled_setString(OLED *self, uint8_t page, const char *str, uint8_t charNum);
OLED_STATUS oled_clearBuffer(OLED *self);
OLED_STATUS oled_setPages(OLED *self, uint8_t firstPage, const uint8_t *data, uint8_t pageCount);
OLED_STATUS oled_setBlockWords(OLED *self, uint8_t x, uint8_t firstPage,
                               const uint32_t *data, uint8_t widthWords, uint8_t pageCount);


oled_ch32文件的内容类似如下，负责声明全局struct和绑bsp层函数

static OLED_STATUS oled_ch32_transmit(OLED *self, uint8_t *data, uint16_t length)
{
    return BSP_I2C_DMA_Transmit(data, (uint8_t)(self->address << 1),length);
}

OLED g_oled = {
    .address = 0x3CU,
    .contrast = 0xcfU,
    .frontBuffer = &oledFrames[0],
    .backBuffer = &oledFrames[1],
    .transmit = oled_ch32_transmit,
};




C：业务层
一般业务层聚合多个组件，之后内部维护自己状态
typedef struct {
    PomodoroDevices devices;
    Preferences prefs;
    NavigationState navigation;
    CountdownState countdown;
    Button button;
    ServiceState service;
    DisplayState display;
} Pomodoro;
和一般c差不多，在此就不再展开了
不过一般在业务层代码比如Pomodoro.c的最底部声明全局变量
Pomodoro app = {
    .devices = {
        .display = &g_oled,
        .encoder = &g_ec11,
        .buzzer = &g_buzzer,
        .tick5ms = &clockTick5ms,
    },
};




细节部分


细节1:关于OP表的使用

OP表很适用于解耦，但是抽象不当会导致可读性下降和性能问题

在如下情况时必须使用op表
A：需要实现继承与多态，例如
typedef struct LocalShellApplication
{
    const char *name;
    const char *usage;
    void *instance;

    LocalShellApplicationStart
        start;

    LocalShellApplicationInput
        input;

    LocalShellApplicationProcess
        process;

    LocalShellApplicationRequestStop
        requestStop;
} LocalShellApplication;

B：上一层级的代码过于屎山急需隔离，或者业务层需要处理多种不同来源的同一格式的业务
typedef struct
{
    const uint8_t *(*const getReceivedFrame)(
        const ETHManager *manager);

    void (*const releaseReceivedFrame)(
        ETHManager *manager);

    uint8_t *(*const getTransmitFrame)(
        ETHManager *manager);

    uint8_t (*const transmit)(
        ETHManager *manager);

    uint8_t (*const isAvailable)(
        ETHManager *self);

} ETHOperations;

const ETHOperations
    usbdEthernetOperations =
{
    .isAvailable =
        USBD_EthernetIsAvailable,

    .getReceivedFrame =
        USBD_EthernetGetReceivedFrame,

    .releaseReceivedFrame =
        USBD_EthernetReleaseReceivedFrame,

    .getTransmitFrame =
        USBD_EthernetGetTransmitFrame,

    .transmit =
        USBD_EthernetTransmit
};
这个ETH可能会处理非USBD的内容，故用op表



在如下的情况下，避免op表
C：只有极少数操作，可以直接调用静态函数，且用途单一
错误示例：
typedef struct
{
    void (*clear)(const JtagRingBuffer *self);
    uint16_t (*used)(const JtagRingBuffer *self);
    uint16_t (*free)(const JtagRingBuffer *self);
    uint8_t (*front)(const JtagRingBuffer *self);
    uint8_t (*take)(const JtagRingBuffer *self);
    void (*put)(const JtagRingBuffer *self, uint8_t value);
    void (*write)(const JtagRingBuffer *self,
                  const uint8_t *data,
                  uint16_t length);
    uint16_t (*peek)(const JtagRingBuffer *self, uint16_t offset, const uint8_t **data);
    void (*consume)(const JtagRingBuffer *self, uint16_t length);
} JtagRingBufferOps;





细节2:针对不可靠信息

vol1中说明了不应该对内部内容进行无意义判空，但是有时外部信息输入到内部后，可能会搞坏内部

所以说需要针对不可靠信息进行过滤，将其转为可靠信息后再送到内部
OLED_STATUS oled_setString(OLED *self, uint8_t page, const char *str, uint8_t charNum)
{
    if (self == NULL || self->backBuffer == NULL || str == NULL || page >= OLED_PAGES) {
        return OLED_INVALID_ARGUMENT;
.......

在收到类似eth发来的page后，应当由内容解析器对page进行过滤和限制

