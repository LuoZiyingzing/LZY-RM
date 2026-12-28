# FreeRTOS 串口队列解析任务
- 创建 LED 周期任务：PC13 推挽输出，使用 `vTaskDelay` 每 500ms 翻转一次，完整亮灭周期约 1s。
- 创建串口事件任务：USART1 使用 DMA + 空闲中断接收 20 字节帧；中断中仅拷贝长度与数据副本入队，任务中完成帧头、帧尾、CRC16 校验并解析 speed、position、current。
- 队列为空时任务阻塞等待，不占用 CPU；中断仅投递不解析。
- 为完成任务书“记录连续翻转时间间隔并分析任务周期”的要求，LED 任务使用 `xTaskGetTickCount()` 记录相邻翻转的 Tick 差值并通过串口打印（约 500 ticks），因此串口输出中会出现 `LED delta` 行，属于周期验证信息。
