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

但进行面向过程编程之前，需要得到批准，且说明面向过程可以减少哪些抽象成本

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
这个ETH可能会处理非USBD，而是其他以太网物理层的内容，故用op表




C：存在回调函数或者依赖硬件层的硬件操作
typedef struct OLED {

........

OLED_STATUS (*transmit)(struct OLED *self, uint8_t *data, uint16_t length);
void (*transmitCallBack)(struct OLED *self, OLED_STATUS result);
} OLED;

为保证驱动的复用性，硬件层的上一层（一般是组件层）操作需要拥有函数指针，而不是静态调用函数






在如下的情况下，避免op表
D：只有极少数操作，几乎不依赖硬件，用途单一，可以直接调用静态函数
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




细节3:用实际需求决定状态和接口（Keep It Simple）

简单的实现来自明确的设计。应当先确认数据流、硬件边界、调用频率和失败行为，再决定需要哪些成员和接口。
花一个小时把职责想清楚，最后只留下少量状态和几个函数，也是 Keep It Simple。

以下以片内 Flash 配置管理器为例，先确定本项目的实际条件：

1. 配置区固定使用 8 页，每页 256B，共 2KB；业务配置当前为 10B。
2. 仅在上电或配置更新时读取，保存也由业务明确请求；每次扫描 8 页的成本可以接受。
3. 调用方接受保存期间的同步等待，平台负责关中断、降频，并在完成后恢复原现场。
4. 业务持有自己的配置，主动调用管理器读取或保存，再自行更新业务状态和外设。
5. 本例只有一个管理器实例，由主循环串行调用，不考虑重入。
6. 所有合法配置均不是全零，约定读取失败时返回全零配置，默认值由业务层决定。

错误示例：

```c
/* 假定 Preferences、ConfigStatus 等类型已定义。 */
typedef struct ConfigManager {
    uint16_t pageCount; // 固定的硬件分配却作为可变成员维护。
    uint16_t dataSize; // 固定的业务布局却作为可变成员维护。
    uint32_t startAddress;
    const uint8_t *flashStartAddress; // 同一个区域起点又保存一份，读写可能使用不同来源。
    Preferences *businessConfig; // 长期引用上层运行配置，管理器主动修改业务对象。
    const Preferences *defaults; // 管理器同时决定业务应该采用什么默认配置。
    uint32_t latestSequence;
    uint16_t currentPage;
    uint8_t latestValid; // 每次操作仍重新扫描全部页，这三项又成为额外同步状态。
    uint8_t dirty;
    uint8_t phase; // 已接受同步保存，却又引入延期保存和异步推进状态。
    void (*notifyBusiness)(Preferences *config); // 保存后反向通知业务更新自身状态。
} ConfigManager;

/* 管理器同时接管存储、业务配置和更新通知。 */
void ConfigManager_Init(ConfigManager *self);
void ConfigManager_Service(ConfigManager *self);
```

这里的问题是把固定条件、可以按需计算的信息，以及不属于本模块的职责一起放进实例。
一个简单的保存操作，需要同时解释配置指针、默认值、缓存序号、当前页、脏标志、状态机和通知回调。
其中一些成员在其他需求下可能有意义，但本例没有对应需求，也没有减少扫描次数，反而增加了同步关系。

正确示例：

配置数据类型应当定义在独立的公共类型头文件中，业务层和配置管理器共同引用。
不能为了取得 Preferences 类型而让配置组件反向包含完整的番茄钟业务头文件。
以下省略页协议和状态枚举的定义，仅展示成员及接口的职责。

```c
#define CONFIG_PAGE_COUNT 8U
#define CONFIG_PAGE_BYTES 256U
#define CONFIG_DATA_BYTES 10U

typedef struct ConfigManager {
    const uint32_t startAddress; // 本实例独占配置区的唯一地址来源。
    const uint8_t *const version; // 引用固件中的六字节版本常量。
    uint32_t WriteBuffer[CONFIG_PAGE_BYTES / sizeof(uint32_t)]; // 本实例持有的完整写页缓冲。
    ConfigFlashState flashState; // 本实例持有的中断和时钟恢复现场。
    ConfigStatus status; // 最近一次操作的结果，由管理器维护。
    void (*const enterFlash)(ConfigFlashState *state); // 平台负责保存现场、关中断和降频。
    void (*const leaveFlash)(const ConfigFlashState *state); // 平台负责恢复原时钟和原中断状态。
    ConfigStatus (*const erasePage)(uint32_t address); // 同步擦除一个物理页。
    ConfigStatus (*const programPage)(uint32_t address, const uint32_t *words); // 同步写入完整一页。
} ConfigManager;

/* 检查配置区，按本项目已经确定的错误处理规则处理无效页。 */
ConfigStatus ConfigManager_Check(ConfigManager *self);

/* 每次从 Flash 读取，刷新函数内的 static Preferences 结果区，再返回其只读地址。
 * 失败时将结果区全部字节清零；下一次读取会覆盖同一结果区。 */
const Preferences *getUserConfig(ConfigManager *self);

/* 仅在本次调用期间借用源配置，构造完整页并同步保存，不保留业务对象地址。 */
ConfigStatus ConfigManager_Save_Block(ConfigManager *self, const Preferences *data);
```

业务调用关系如下：

```text
上电或需要刷新配置
    业务调用 getUserConfig
    管理器在受保护访问区间内扫描 Flash、校验并读入静态 RAM 结果区
    管理器恢复访问现场，返回只读结果地址
    业务检查无效标记和参数范围，自行采用配置或默认值，再更新自身状态和外设

用户确认保存
    业务调用 ConfigManager_Save_Block，传入这次需要保存的配置
    管理器构造写页缓冲，选择目标页，擦除、写入并读回验证
    保存成功后，业务主动重新读取并更新自身状态
```

本例应当保留的简单关系：

1. 固定页数和配置大小使用编译期常量，并用编译期检查核对实际结构大小。
2. 每次需要时扫描 8 页，临时计算最新序号和目标页；不额外维护一份长期缓存再与扫描结果同步。
3. 管理器仅持有自己的写页缓冲、操作结果和平台现场；业务状态由业务层维护。
4. 读取使用函数内静态 RAM 结果区，返回只读指针；业务需要长期保留某份配置时自行复制。
5. Flash 的实际读取必须在允许访问的时钟和保护区间内完成，返回后的业务代码访问 RAM 结果。
6. 全零已经被约定为非法配置，因此无需再同时维护 latestConfigValid 或包装一层 valid 返回结构。
7. 只在硬件边界保留必要的平台函数指针，不为检查、选页和 CRC 等内部步骤再增加操作表。
8. 已接受同步保存时，直接完成本次操作，不提前增加异步状态机、保存队列和业务通知机制。

静态结果区由所有调用共享，下一次读取会覆盖旧内容，业务层必须遵守这个借用期限。
它适用于本例的单实例、不可重入条件；实际出现多实例或重入需求时，再调整结果区的持有方式。
全零无效也依赖业务取值约定，不能用于允许全零合法配置的业务。

简化之后，标识、版本、CRC、地址范围、读写保护以及写入验证仍必须保留。
空白页和校验失败页应当明确区分，校验失败页按项目约定擦除处理；新记录确认成功前应当保留最新有效记录。
这些是当前存储需求的正确性边界。Keep It Simple 要减少的是无需求的状态和间接关系。


