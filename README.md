# LZY-RM 电控梯队考核项目


##Project Structure

```text

LZY-RM/
├── app/                     #
│   ├── freertos_task/       # FreeRTOS 任务代码在这里！！！！
│   └── control/             # 串级 PID、自稳云台控制算法
├── docs/                    # 学习笔记
│   └── task1_uart_queue/    # FreeRTOS任务截图和录屏
├── hardware/                # 硬件底层驱动层
│   ├── can/                 # CAN 通信驱动代码
│   ├── motor/               # RM/DM 电机控制与数据解析
│   └── imu/                 # IMU 
├── middleware/              # 中间件与算法库
│   └── vqf/                 # 
└── README.md                # 项目总说明
