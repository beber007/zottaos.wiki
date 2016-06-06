No universal OS exists that can suit all circumstances. It's a matter of concessions and ZottaOS is no exception. ZottaOS is a family of easy to use lightweight RTOSes with low overhead and that has unusual characteristics for its size.

ZottaOS supports 2 types of tasks (threads or processes): periodic and event-driven tasks. Periodic tasks are characterized by a period P (time interval separating 2 consecutive activations) and a deadline D (time interval separating its activation and its completion), (D = P). The length of period P depends on the quartz in use and on the microcontroller, but it is at least 1 year. As illustrated on Example 1 below, modifying the temporal characteristics of a periodic task is straightforward.

``` C
void Task(void *); /* Task prototype line. */

int main(void)
{
  int i; /* Local variable that vanishes when booting ZottaOS. */
  /* Initialize the application and then create two identical tasks with an
  ** execution time of 100 timer ticks, a deadline of 900 ticks and a period
  ** of 1000. */
  OSCreateTask(Task,0,100,900,1000,NULL);
  OSCreateTask(Task,0,100,900,1000,NULL);
  /* Perform other initializations: configure peripherals according to the specifi-
  ** cations of the application. */
  /* Initialize the timer. */
  return OSStartMultitasking(); /* Boot up ZottaOS. */
} /* end of main */

void Task(void *argument)
{ /* The argument is a task parameter. */
  static int i; /* Local permanent variable shared amongst all instances of
                ** this task. */
  int j;        /* Local variable recreated at each execution of Task. */
  /* Code of the task. */
  OSEndTask(); /* Inform ZottaOS that the instance has completed. */
} /* end of Task */
```
Example 1: Periodic task creations with identical code for 2 created tasks. Only the memory limits the number of application tasks.

Event-driven tasks become active upon an explicit request. These tasks are synchronous in respect to the events that spawned them.

``` C
void PeriodicTask(void *); /* Task prototype lines. */
void EventDrivenTask(void *);
void *EventQueue; /* Queue of events */

int main(void)
{
  /* Initialize the application and then create a periodic task. */
  OSCreateTask(PeriodicTask,0,100,900,1000,NULL); /* Create an event. */
  EventQueue = OSCreateEventDescriptor();
  /* Create an event-driven task activated by the created event and 
  ** having a maximum workload of 200 ticks. */
  OSCreateSynchronousTask(EventDrivenTask,200,EventQueue,NULL);
  /* Initialize the timer and then start the application. */
  return OSStartMultitasking(); /* Boot up ZottaOS. */
} /* end of main */
 
void PeriodicTask(void *argument)
{
  /* Do something useful here and then signal an event. */
  OSScheduleSuspendedTask(EventQueue);
  /* Finish up and then terminate. */
  OSEndTask(); 
} /* end of PeriodicTask */ 

void EventDrivenTask(void * argument)
{ 
  /* Process the signaled event and then suspend the task until the next event. */
  OSSuspendSynchronousTask();
  /* End this instance. */
} /* end of EventDrivenTask */
```
Example 2: Creation of a periodic task that activates an event-driven task. An interrupt handler can also invoke event-driven tasks and it is also possible to associate several tasks to the same event. Only the memory limits the number of events and the number of event-driven tasks.