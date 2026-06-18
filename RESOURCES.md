# 嵌入式硬件（电赛方向）Resources

## Knowledge — 教材与教程

- 《电子设计从零开始》— 杨欣 (电赛经典入门)
- 《实用电子元器件与电路基础》— Paul Scherz (零基础理解元件)
- 《STM32库开发实战指南》— 刘火良 (STM32开发)
- 《模拟电子技术基础》— 童诗白 (运放/滤波/电源)
- B站: 野火STM32教程 / 正点原子STM32教程
- 电子发烧友论坛 elecfans.com / 21ic电子网

## Wisdom (Real Projects — From GitHub) ⭐⭐⭐ 教学核心素材

### 已下载到本地的5个真实赛题项目

```
reference/competition-sources/
├── Medicine-Delivery-Car/         (No-Lim/2026 — 移动打靶/物流车) ⭐⭐⭐
├── color_track_gimbal/            (CodeMzt/2026 — 云台视觉追踪) ⭐⭐⭐
├── pan-tilt-visual-tracking/      (KarmanLine630/2026 — 双闭环步进云台) ⭐⭐
├── STM32-PID-Line-Follower/       (sametoguten/72⭐ — 循迹PID) ⭐⭐
└── STM32-TB6612-dual-mode/        (cat69501 — TB6612+编码器+舵机) ⭐⭐⭐
```

### 🎯 每个项目对应教学的模块

| 教学主题 | 最佳参考项目 | 为什么选这个 |
|---------|------------|------------|
| **STM32CubeMX工程结构** | Medicine-Delivery-Car | 完整工程（Drivers/、MDK-ARM/、.ioc），2026年最新 |
| **TB6612电机驱动 + 编码器** | STM32-TB6612-dual-mode | README有完整引脚定义表，差速+阿克曼双模式 |
| **PWM调速 (TIM配置)** | Medicine-Delivery-Car tim.c | 真实赛题用的PWM配置 (Prescaler=84-1, Period=1000) |
| **串口通信 (与K230/视觉)** | Medicine-Delivery-Car usart.c + K230.py | 协议完整，USART1/2/6 三种用途 |
| **K230视觉端代码** | Medicine-Delivery-Car K230.py | 真实部署在K230上的Python代码 |
| **K230颜色识别 + 串口发坐标** | color_track_gimbal k230_main.py | 协议: `$X Y$\r\n` @ 115200 |
| **云台PD控制 (双轴)** | color_track_gimbal control.c + pid.c | 工业级PID实现：死区、微分先行、积分分离、增量式 |
| **闭环步进电机控制** | pan-tilt-visual-tracking stm32_main.c | STM32F407 + 闭环步进云台，PD+前馈控制 |
| **PID循迹算法 (基础)** | STM32-PID-Line-Follower main.c | 72⭐学术项目，论文级别，参数简单(Kp=0.002, Ki=0.001, Kd=15) |
| **路径规划 / 状态机** | Medicine-Delivery-Car main.c | enum {left_90, right_90, back_180_l, back_180_r, straight, final} 状态机 |
| **多任务调度 (MultiTimer)** | Medicine-Delivery-Car MultiTimer.c | 非RTOS多定时任务方案 |
| **CubeMX IOC配置文件** | Medicine-Delivery-Car Tricycle.ioc / STM32-PID-Line-Follower LineFollower.ioc | 直接看时钟树/外设配置 |

## Wisdom (Communities)

- 电赛QQ群/微信群 — 各校电赛队伍
- 电子发烧友论坛 — 电赛板块
- B站电赛相关UP主 (野火/正点原子)

## Gaps

- 需要知道用户学校电赛培训是否有指定方向 (电源/控制/信号)
- 需要确认视觉队友用的K230具体型号 (CanMV K230? K230D?)

## 我的教学计划

1. ✅ Lesson 1-2: 基础概念 + 系统概览
2. ✅ Lesson 3: 电机驱动 (PWM+H桥+TB6612) — **改写时直接用 STM32-TB6612-dual-mode 的真实引脚图**
3. 📝 Lesson 4: 编码器 + PID基础 — **用 STM32-PID-Line-Follower 的精简版代码 + color_track_gimbal 的工业级PID**
4. 📝 Lesson 5: 串口通信 + 与K230对接 — **直接用 Medicine-Delivery-Car 的usart.c + K230.py 真实协议**
5. 📝 Lesson 6: 云台控制 + 闭环 — **用 color_track_gimbal 的PD云台代码 (移动打靶核心)**
6. 📝 Lesson 7: 状态机 + 多任务 — **用 Medicine-Delivery-Car main.c 的状态枚举**
7. 📝 Lesson 8: 系统集成与调试
