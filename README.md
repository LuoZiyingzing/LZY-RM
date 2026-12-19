# LZY-RM 电控梯队考核项目


##仓库目录结构 (Project Structure)

```text
LZY-RM/
├── docs/                    # 学习笔记
│   ├── task1_uart_queue/    # 任务截图和录屏
├── hardware/                # 硬件底层驱动层 (BSP)
│   ├── can/                 # CAN 通信驱动代码
│   ├── motor/               # RM/DM 电机控制与数据解析
│   └── imu/                 # IMU 传感器数据读取
├── middleware/              # 中间件与算法库
│   └── vqf/                 # 移植的开源 VQF 姿态解算库
├── app/                     # 应用层业务逻辑
│   ├── freertos_task/       # FreeRTOS 任务与串口队列解析
│   └── control/             # 串级 PID、自稳云台控制算法
└── README.md                # 项目总说明
