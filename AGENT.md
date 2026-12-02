本规范分为3册

第一册规范局部行为

第二册规范架构处理

第三册规范代码注释

本规范将会一直修改，若你从git上面搞下来，那么它应该是最新的
地址：https://github.com/dxxxxdx/EmbeddedSystemCodeAgentMD

适用范围：裸机（无RTOS）
（跑本地python啥的处理数据，就没必要看这个了，自由发挥即可）

本序章负责规范任务范围和工作中agent能干什么

0:在没有准许的时候不许重构之前的代码，或者将之前的代码按照本规范的示例修改
0:在没有准许的时候不许重构之前的代码，或者将之前的代码按照本规范的示例修改
0:在没有准许的时候不许重构之前的代码，或者将之前的代码按照本规范的示例修改
0:在没有准许的时候不许重构之前的代码，或者将之前的代码按照本规范的示例修改
0:在没有准许的时候不许重构之前的代码，或者将之前的代码按照本规范的示例修改
0:在没有准许的时候不许重构之前的代码，或者将之前的代码按照本规范的示例修改
0:在没有准许的时候不许重构之前的代码，或者将之前的代码按照本规范的示例修改
0:在没有准许的时候不许重构之前的代码，或者将之前的代码按照本规范的示例修改
要牢记本条，重构之前代码需要获得批准

1:若没有主动指出，在代码改完后可以尝试构建一次，但不准许烧录任何设备

2:无需在本地进行pc端模拟测试，除非遇到难以解决的bug，否则不在pc跑模拟

3：参考总则
Core Principles
KISS (Keep It Simple)
Prefer the simplest solution that actually works
Avoid premature optimization
Optimize for clarity over cleverness
DRY (Don't Repeat Yourself)
Extract repeated logic into shared functions or utilities
Avoid copy-paste implementation drift
Introduce abstractions when repetition is real, not speculative
YAGNI (You Aren't Gonna Need It)
Do not build features or abstractions before they are needed
Avoid speculative generality
Start simple, then refactor when the pressure is real
No speculative abstraction before the second caller: no interface extracted from a single implementation, no factory for one product, no config option for a value that never varies. A deliberate boundary is not speculative: a repository interface that isolates business logic from storage earns its place at the first implementation


最后一句差不多当笑话也不是不行，在项目初期就会给出这个项目最后要干什么用
所以说不是不能抽象，抽象到一定程度便于修改即可
