##ZottaOS-Hard

Supports 2 preemptive algorithms to schedule real-time tasks: fixed-priority (RMS or DMS) and dynamic priority (EDF);
Common execution stack for all tasks to minimize RAM usage;
Operating systems typically inhibit interrupts when accessing internal data structures. Although this reduces the code size of the kernel, the uninterruptible processing that is performed introduces a variable latency that may be significantly long. To get around this problem, all ZottaOS kernels use concurrent non-waiting algorithms implemented by atomic instructions, i.e., indivisible instructions. The internal structures are accessed and updated without blocking the calling task.
Preemptive context switching; Support for queued concurrent FIFO intertask communication;
Support for concurrent LIFO update of arbitrary sized datum between tasks.

[Download product flyer (PDF 90 kB)](https://github.com/beber007/zottaos/blob/master/docs/ZottaOSHard.pdf)

ZottaOS-Hard is configurable with the ZottaOS MSP430 Configurator Tool.

[Download ZottaOS MSP430 Configurator Tool flyer (PDF 143 kB)](https://github.com/beber007/zottaos/blob/master/docs/ZottaOSConfigurator.pdf)

##ZottaOS-Hard Power-Aware (PA)

Identical to ZottaOS-Hard but allows low-power management by dynamically scaling the core voltage and adjusting the processor frequency. When compared with an application that enters sleep mode as soon as the processor becomes inactive, the additional energy saving are: 

| Processor Utilization [%] | Energy Saving Ratio [%] |
| ------------------------- |:-----------------------:|
| 10 – 25                   | 35 – 28                 |
| 25 – 50                   | 28 – 22                 |
| 50 – 75                   | 22 – 15                 |
| 75 – 95                   |	15 – 5                  |

[Download product flyer (PDF 98 kB)](https://github.com/beber007/zottaos/blob/master/docs/ZottaOSHardPA.pdf)

##ZottaOS-Soft

To guarantee that each thread meets its deadline, hard real-time systems are designed and tested under worst-case situations where tasks have maximum executing time, minimum release intervals and minimum deadlines. Such a design may result into an overly sized system having poor resource utilization, especially when the tasks have very variable execution times.

ZottaOS-Soft is an enhancement of ZottaOS-Hard. Consecutive task executions are partitioned into mandatory and optional invo­ca­tions. Mandatory invocations have precedence over optional ones and are conditioned by a hard real-time scheduler. Optional invocations on the other hand are dispatched only when the sched­uler can assert that they will not overrun their deadlines. Tasks are characterized by an additional couple (m,k), 0 < m = k, which specifies that among any k consecutive releases of the task, at least m must meet their deadlines. These m instances are mandatory, while the remaining k – m are optional. (Hard real-time tasks created by setting m = k.)

[Download product flyer (PDF 90 kB)](https://github.com/beber007/zottaos/blob/master/docs/ZottaOSSoft.pdf)

ZottaOS-Soft is configurable with the ZottaOS MSP430 Configurator Tool.

[Download ZottaOS MSP430 Configurator Tool flyer (PDF 143 kB)](https://github.com/beber007/zottaos/blob/master/docs/ZottaOSConfigurator.pdf)
