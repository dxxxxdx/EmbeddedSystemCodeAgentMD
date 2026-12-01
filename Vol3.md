

本文档规范嵌入式C语言设计
第三册（针对注释的规范）
本册针对注释行为进行规范


注释默认使用utf-8，中文注释


本册只给出示例与解释，没有反面教材，没有反面教材，没有反面教材


本册提前给出关键字词典，写注释的时候需要多用这些词，或者围绕这些词展开描述

仅仅：表示最强限定（或者“仅”），排除其他因素
参考短语：本缓冲区仅仅被OLED拥有，仅作为显存缓冲区

必须：表示无条件要求，或满足指定条件后必须执行
参考短语：在调用XX后必须及时执行XXX，否则会出错溢出

应当：用于表示被谁操作
参考短语：应当仅被编译期常量决定

负责：用于表示权能（需要执行，分时间片后才有效果）
参考短语：LocalShell负责 1:保存键盘输入，2:维护命令行状态.......

维护：用于表示改变，推进标志位或者状态（宾语必须是标志位或者状态）
参考短语：本标志位被BSP_I2CTransmit的结果维护

更新：用于表示对数据更新（宾语仅仅是数据，而不是标志位）
参考短语：本函数负责更新按键被按下的次数
参考短语：在此处更新按钮被按下的时间的systick

持有：表示持有类型的聚合
参考短语：Pomodoro持有display对象

引用：表示引用类型的聚合
参考短语：Pomodoro引用systick

借用：表示临时成为某个对象的拥有者
归还：表示不再为某个对象的拥有者
参考短语：本函数尝试借用缓冲区，若缓冲区还被DMA借用，则会申请DMA归还缓冲区


这些词还可以搭配“不”表示否定，例如“不仅仅”




1：针对结构体的注释

需要表明每一个成员的含义
每个成员使用单行注释，中间不留空行
一般不要超过5行
容易被人猜到的内容例如 
“7 位 I2C 地址，仅由实例初始化配置决定，运行期间不得修改”
“不得修改”的行为很容易被预测，可以简化为
“7 位 I2C 地址，初始化后不再修改”


示例

/*
 * 番茄钟应用实例，持有配置、内部状态机、服务状态及绘图暂存区。
 * 通过设备依赖表引用外部设备和时基。
 * Pomodoro_Service 负责分时间片推进本实例的业务。
 */
typedef struct {
    // 本实例持有的设备依赖表，引用外部显示屏、编码器、蜂鸣器及 5 ms 时基。
    // 被引用对象必须在本实例使用期间保持有效。
    PomodoroDevices devices;
    // 本实例持有的用户配置，包含显示、声音和计时预设。
    // 应当由本实例的配置业务更新参数，维护静音标志位。
    Preferences prefs;
    // 本实例持有的内部导航状态机。
    // 导航业务更新页面、选中项和编辑值，维护编辑目标标志位。
    NavigationState navigation;
    // 本实例持有的内部倒计时状态机。
    // 计时业务更新剩余节拍，维护休息阶段及暂停标志位。
    CountdownState countdown;
    // 本实例持有的内部按键识别状态机。
    // 初始化后仅由 sampleButton 更新按键时间，维护消抖及手势识别标志位。
    Button button;
    // 本实例持有的服务运行状态，初始化标志位仅由 Pomodoro_Init 维护。
    // Pomodoro_Service 更新处理节拍及提示起始时间，维护提示可见标志位。
    ServiceState service;
    // 本实例持有的绘图文本暂存区，仅由内部绘图函数更新。
    DisplayState display;
} Pomodoro;

/*
 * OLED 显示组件实例，持有配置、传输状态及内部发送状态机。
 * 引用平台层提供的显存缓冲区和发送接口。
 * OLED_Service 负责分时间片推进初始化、画面交换及发送流程。
 */
typedef struct OLED {
    // 本实例的 7 位 I2C 地址，初始化后不再修改。
    const uint8_t address;
    // 本实例的传输状态数据，仅由驱动内部函数及完成回调更新。
    // 发送期间为 OLED_BUSY，完成回调写入最终结果。
    volatile uint8_t status;
    // 本实例的自动刷新标志位，应当由外部使用者维护。
    // 为 1 时，OLED_Service 负责在每帧成功完成后继续发送整屏。
    uint8_t autoFlush;
    // 本实例的画面提交标志位，由 oled_Init、oled_Flush 及内部交换函数维护。
    // 置位表示后台画面待提交，OLED_Service 完成交换后清零。
    uint8_t exchangeBuffer;
    // 本实例的发送状态机阶段，初始化后仅由 OLED_Service 更新。
    uint8_t phase;
    // 本实例的对比度配置，由 oled_setContrast 更新。
    // OLED_Service 在下一次发送窗口命令时读取并应用。
    uint8_t contrast;
    // 本实例引用的前台显存，由平台层提供，绘图端不写入。
    // 像素发送期间借用给 DMA，归还前必须保持数据有效且不变。
    // 初始化后，本引用仅由内部交换函数更新。
    oledBuffer *frontBuffer;
    // 本实例引用的后台显存，由平台层提供。
    // 数据应当仅在主循环中由绘图函数及内部交换函数更新。
    // 内部交换函数更新本引用，并复制交换后的前台画面。
    // 不得跨 OLED_Service 调用缓存本引用。
    oledBuffer *backBuffer;
    // 本实例引用的平台层发送接口，初始化时绑定。
    // 平台层负责提交完整数据流，OLED_OK 仅表示 DMA 已启动。
    // 启动成功后，DMA 借用 data 指向的数据，完成回调前必须保持有效且不变。
    OLED_STATUS (*transmit)(struct OLED *self, uint8_t *data, uint16_t length);
    // 本实例引用的内部完成回调，由 oled_Init 绑定。
    // 平台层必须在传输完成或出错后调用，归还借用的数据。
    // 回调仅更新 status，后续发送和缓冲交换由 OLED_Service 负责。
    void (*transmitCallBack)(struct OLED *self, OLED_STATUS result);
} OLED;




2:函数内部的注释

函数内部的注释在代码可溯源性上有很大作用


函数内部注释：

需要描述如下内容

热路径做了几件事 -> 这件事里面做了什么 -> 分发给xxx处理xxx

经过运算的临时变量需要说明来源



函数头部注释：
先总结此函数干了什么，使用两行// ==============隔开
之后说明函数内部热路径做了什么事情（头部和内部需要保持一致），以及什么时候会做这些事情

示例：

// ============================================================================
// 番茄钟应用周期服务，负责分时间片推进业务，并按变化刷新界面。
// ============================================================================

// 1. 推进显示传输。
// 2. 推进蜂鸣器与倒计时。
// 3. 处理到时提示。
// 4. 分发用户输入。
// 5. 按变化刷新界面。
// 第 1 项每次调用均执行，第 2～5 项仅在 5 ms 时基变化后执行。

void Pomodoro_Service(Pomodoro *const app)
{
    // 1. 推进显示传输。
    // 分发给 OLED_Service 推进 DMA 发送，不受 5 ms 节拍限制。
    OLED_Service(app->devices.display);

    // 读取时基并计算经过的节拍数，没有新节拍时结束本次业务。
    uint32_t now = *app->devices.tick5ms;
    uint32_t elapsed = now - app->service.lastTick;
    if (elapsed == 0U) return;
    app->service.lastTick = now;

    // 2. 推进蜂鸣器与倒计时。
    // 分发给 Buzzer_Service 推进播放，保存剩余秒数供后续判断刷新。
    // 分发给 advanceTimer 更新剩余时间并处理计时阶段切换。
    Buzzer_Service(app->devices.buzzer, now);
    uint32_t oldSeconds = secondsRemaining(app);
    uint8_t expired = advanceTimer(app, elapsed);

    // 3. 处理到时提示。
    // 阶段结束时更新提示起始时间，置位提示可见标志位。
    // 未静音时，分发给 Buzzer_Play 启动限时提示音。
    if (expired) {
        app->service.notice.startedAt = now;
        app->service.notice.visible = 1U;
        if (!app->prefs.sound.muted)
            Buzzer_Play(app->devices.buzzer, app->prefs.sound.volume, now, ALERT_DURATION_TICKS);
    }
    // 根据提示持续时间维护可见标志位，超时后清零。
    uint8_t clearNotice = app->service.notice.visible &&
                         now - app->service.notice.startedAt >= NOTICE_DURATION_TICKS;
    if (clearNotice) app->service.notice.visible = 0U;

    // 4. 分发用户输入。
    // 分发给 EC11_Read 读取旋转量和按键状态，
    // 再由 sampleButton 推进按键消抖及手势识别。
    EC11Input input;
    EC11_Read(app->devices.encoder, &input);
    Gesture gesture = sampleButton(&app->button, input.buttonDown, now);
    // 旋转量分发给 turn，更新当前选中项或编辑值。
    if (input.rotation != 0) turn(app, input.rotation);
    // 有效手势先清除到时提示，再分发给 press 处理对应业务。
    if (gesture != NO_CLICK) {
        app->service.notice.visible = 0U;
        press(app, gesture);
    }

    // 5. 按变化刷新界面。
    // 输入、计时阶段、提示或剩余秒数变化时，
    // 分发给 refreshDisplay 刷新界面。
    if (input.rotation != 0 || gesture != NO_CLICK || expired || clearNotice ||
        secondsRemaining(app) != oldSeconds) refreshDisplay(app);
}


