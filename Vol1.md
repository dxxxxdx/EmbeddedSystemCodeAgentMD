本文档规范嵌入式C语言设计
第一册（针对局部的规范）
本册针对代码的局部行为进行规范


适用范围：裸机（无RTOS）

1:变量规范
项目偏向使用大或者小驼峰，函数准许一个带下划线的前缀和后缀，例如

BSP_SPIDMA_Init() 前缀+后缀

BSP_I2CTransmit() 前缀

BSP_I2CTransmit_DMA() 前缀+后缀

oled_setString() 前缀

Screen_Service() 后缀

TXRingPop()

前缀一般表明函数所属，后缀描述功能的方式（例如_DMA,_Block)
(Init和Service一般也作为后缀，虽然它描述的是内容，就把它当作不成文的语法规定吧）

全局变量也为大驼峰，但尽可能不在项目内随手撒小全局变量（尤其是uint32，uint16，uint8这种小变量）
大全局变量可以撒（变量声明位置会在后面说明）
全局变量准许带下划线后缀描述单位等
例如

Systick_5ms （uint32）

length_u8 (uint8)

USBKeyboardAvailable （uint8）

g_OLED

g_W25Q64


若原有库函数名不符合规范，不要修改原有变量和函数名，只针对项目推进中的新名字保持此规范
项目禁用bool，枚举的时候用uint8

2:内存管理

目前裸机代码下，一律执行全部静态分配的方案，便于反汇编查找等
也就是说绝大多数变量生命周期都是开机后活到死

正确示例：
在 OLED.c 下进行全局变量声明 g_OLED = {0};
在NetWorkManager下
NetworkManager networkManager =
{
    .ethernet =
        ETH_MANAGER_INITIALIZER(.....),
            ......
}
两者之间区别在于是否唯一拥有，有必要的聚合层直接用宏静态构建

错误示例：在main函数中 OLED oled = {0}或Buffer ={0}

也准许的特例

    uint8_t *const reply =
        ETH_TransmitBegin(
            manager,
            &request[
                ARP_OFFSET_SENDER_MAC],
            ARP_ETHERTYPE);

    ARP_BuildReply(
        reply,
        request);
        
    
在栈上临时构造小数组
长期存活的实例和缓冲区必须静态分配，临时标量、指针及小数组允许在栈上声明





几乎所有变量都需要区分编译期和运行期
但是需要注意的是，有时可以故意将编译期常量写为运行期const
包括但不限于以下说明的硬件变量在项目中均视为编译期常量（除非有声明可能会变动）
MCU晶振的频率以及主频
MCU的型号
外部flash的型号
单片机外围io口作用（比如一个口是输出，那么一般就不再考虑把它改为输入）


3.BSP层规范

遇到厂家写的垃圾库需要及时汇报
wch的反面教材
void GPIO_Init(GPIO_TypeDef *GPIOx, GPIO_InitTypeDef *GPIO_InitStruct)
{
    .......
    
#if defined (CH32V20x_D6)
    if((GPIOx == GPIOC) && MCU_Version){
        GPIO_InitStruct->GPIO_Pin = GPIO_InitStruct->GPIO_Pin >> 13;
    }
    
    .....
}
&& MCU_Version 这种恶心人操作违背多种规则的库需要及时汇报

有厂家库的时候，避免如下类型函数调用，而是直接使用厂家的宏写一个BSP_XXXXX_Init这种操作寄存器
void USART_Init(USART_TypeDef *USARTx, USART_InitTypeDef *USART_InitStruct)
void USART_SendData(USART_TypeDef *USARTx, uint16_t Data)

若厂家库中只有寄存器操作，且和系统启动强相关，则可以使用库函数，例如：
void SystemInit (void)
{
  RCC->CTLR |= (uint32_t)0x00000001;
  RCC->CFGR0 &= (uint32_t)0xF0FF0000;
  RCC->CTLR &= (uint32_t)0xFEF6FFFF;
  RCC->CTLR &= (uint32_t)0xFFFBFFFF;
  RCC->CFGR0 &= (uint32_t)0xFF00FFFF;
  RCC->INTR = 0x009F0000;
  SetSysClock();
}









4.合理判空

可接受的判空：
A：入口处检查null和对象是不是正在运行的
void OLED_Service(OLED *self)
{
    if (self == NULL || self != activeOled) return;
.........
B：只跑一次的init检查
OLED_STATUS oled_Init(OLED *self)
{
    if (self == NULL || self->address > 0x7FU || self->frontBuffer == NULL ||
        self->backBuffer == NULL || self->frontBuffer == self->backBuffer ||
        self->transmit == NULL) {
        return OLED_INVALID_ARGUMENT;
    }

C：数据来源为非单片机内容（此时必须严格检查，外界内容一律不可信）
static void USB_HandleSetConfiguration(
    const USB_SETUP_REQ *setup)
{
    if ((setup->bRequestType != 0x00U) ||
        (setup->wIndex != 0U) ||
        (setup->wLength != 0U) ||
        ((setup->wValue != 0U) &&
         (setup->wValue !=
          USB_DEVICE_CONFIGURATION)))
    {
        USB_Endpoint0Stall();
        return;
    }
    
    
以下为不可接受的判空
    
D：为错误的调用埋单
OLED_STATUS oled_setString(OLED *self, uint8_t page, const char *str, uint8_t charNum)
{
    if (self == NULL || self->backBuffer == NULL || str == NULL || page >= OLED_PAGES) {
        return OLED_INVALID_ARGUMENT;
.......
此处应当在注释中写好调用规则
（若调用者是示例C中的外来信息，也不应该由oled_setString做内容过滤，这属于架构问题，参见vol2）




5.反汇编规范（以rv32为例）
写中断或者有部分attribute的时候，需要检查反汇编，例如wch的单片机的中断函数需要mret而不是ret，完成后需要检查反汇编

遇到大量对齐数据搬运，不要用nano库的memcpy，而是自己写按lwsw搬运的32位搬运提高总线带宽（如果不能确定对齐或者只搬几十个字节这种，依旧选择memcpy）



6.cmake配置规范
cmake不要去写自动化代码填编译工具路径，留好set(TOOLCHAIN_PATH "/home/dxxdx/pub/RISC-V Embedded GCC15")这种

编译参数默认 -Og，剩下的可以自己去厂家找他们推荐的参数

需要在编译后能看到吃了多少flash和ram

一般而言，先检查/bin有没有一个叫eanaly的软件，若有，则用它输出符号表的csv到编译结果文件夹

如果没有就去git搞一个，直接下预编译好的就行（不要直接跑py，因为虚拟环境可能不支持，跑编译好的exe，实在不行就自己编译一个）
链接：  https://github.com/dxxxxdx/Eanaly

