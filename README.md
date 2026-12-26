# STM32F103C8T6 FreeRTOS LED 周期任务与串口事件任务

##  1.系统设计

###  FreeRTOS 任务

| 任务 | 函数 | 优先级 | 栈大小 | 说明 |

|---|---|---|---|---|

| LED 任务 | `vTaskLED` | 1 | 128 字 | 翻转 LED 并记录翻转间隔 |

| 串口事件任务 | `vTaskQUEUE` | 2 | 256 字 | 阻塞等待队列消息，解析电机反馈帧 |

### LED 周期任务

`vTaskLED` 的执行流程如下：


1. 翻转 PB1 上的 LED；

2. 读取当前系统 Tick；

3. 记录相邻两次翻转之间的 Tick 差；

4. 延时 500 ms；

5. 循环执行。



任务启动后的第一次翻转只设置计时起点，从第二次翻转开始记录间隔，共记录 10 个间隔。记录完成后，`toggle\_count` 为 11，`toggle\_intervals\[0..9]` 保存这 10 个间隔值。



记录数据通过调试器读取。



###  串口接收与消息队列



`vTaskQUEUE` 启动时调用：



```c

HAL_UART_Receive_DMA(&huart1, pdata, 20);

```



开始接收第一帧。之后任务一直阻塞等待队列消息：



```c

xQueueReceive(queue1, &b, portMAX_DELAY);

```



收到消息后，任务依次执行：



1. 检查消息长度是否为 20；

2. 检查帧头是否为 `AA 55`；

3. 检查命令码是否为 `01`；

4. 检查数据长度是否为 `0C`；

5. 检查帧尾是否为 `0D 0A`；

6. 调用 `verify_CRC16_check_sum()` 校验 CRC；

7. 校验全部通过后，使用 memcpy将三个小端 float 写入 speed、position、current。



任何一步失败都会直接 continue，不会更新反馈变量。



###  中断与任务协作流程



```text
USART1 RX DMA 接收满 20 字节
            │
            ▼
HAL_UART_RxCpltCallback
  ├─ 复制 pdata 到队列消息
  ├─ 设置消息长度 len = 20
  ├─ xQueueSendFromISR() 入队
  ├─ portYIELD_FROM_ISR()
  └─ HAL_UART_Receive_DMA() 重启接收
            │
            ▼
vTaskQUEUE 阻塞等待队列
            │
            ▼
检查长度、帧头、命令、长度、帧尾、CRC
            │
            ▼
更新 speed、position、current
            │
            └─ 继续等待下一条消息
```



##  2. 任务一：LED 周期记录与分析

### 记录方法



工程在 vTaskLED 中使用 xTaskGetTickCount() 记录相邻翻转的 Tick 差值。验证方法：



1. 运行debug程序；

2. 使 11 次翻转完成；

3. 在调试器中暂停程序        

4. 在Expressions 中添加变量:`toggle_intervals`



###  实测数据

数据在任务开始运行后测试，此时串口并未接受数据，测得几次数据，toggle_intervals数组中元素数值均为500



## 3. 任务二测试方法



### 发送测试帧



使用vofa的rawdata格式发送十六进制数据，参数设置为：



- 波特率：115200

- 数据位：8

- 停止位：1

- 校验位：无

- 发送格式：HEX

- 无附加回车、换行或其他字节



测试帧如下：



AA 55 01 0C 00 00 C8 42 00 00 B4 42 00 00 C0 3F D3 86 0D 0A



###  结果



发送该帧后，在调试器中看到：





speed    = 100.0

position = 90.0

current  = 1.5      

