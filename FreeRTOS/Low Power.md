## I. Overview
- It is common to place the [[MCU]] into a low power mode on [[FreeRTOS]] using the idle task hook.
	- However, if the frequency of the tick interrupt is too high (wake from idle is too frequent), ==the energy used to enter and exit the low power state will outweigh any potential power saving== gains for all but the lightest power saving mode.
- [[FreeRTOS]] provides us the ==tickless idle mode== that stops the periodic tick interrupt during the idle periods (when there are no application tasks that are able to execute except the idle task) => Allow the [[MCU]] to remain in a deep sleep mode until either an interrupt occurs, or it's time for the kernel to transition a task into the Ready state.
## II. Sleep modes
- There are 3 types of sleep modes
	- ==eAbortSleep==: This denotes that a task has been made into Ready state, a context switch was pended or a tick interrupt has already occurred but was pended since the scheduler was suspended.
	- ==eStandardSleep==: Allows to enter a sleep mode that will not last longer than the expected idle time.
	- ==eNoTaskWaitingTimeout==: Entered when not task is waiting for a timeout, so it's ==safe to enter a sleep mode that can only be exited by an external interrupt or reset==.
## III. Operations
### 1. Enable
- In order to use this feature, we must set the constant ==configUSE_TICKLESS_IDLE = 1== in [[FreeRTOSConfig.h]].
- If we se this constant ==configUSE_TICKLESS_IDLE = 2==, it is allowed for user to define the tickless idle functionality for any [[FreeRTOS]] port.
- In case this feature is enabled, the kernel will call the ==portSUPPRESS_TICKS_AND_SLEEP()== macro when the 2 following conditions are met
	- Idle task is the only task able to run because all the applications tasks are either in the Blocked state or in the Suspended state.
	- At least N further complete tick periods will pass before the kernel is due to transition an application task out of the Blocked state, where N is set by the constant ==configEXPECTED_IDLE_TIME_BEFORE_SLEEP== in [[FreeRTOSConfig.h]]
```c
portSUPPRESS_TICKS_AND_SLEEP( xExpectedIdleTime )
```
- Another way to implement the tickless mode is override the weakly defined function
```c
void vPortSuppressTicksAndSleep( TickType_t xExpectedIdleTime );
```
- To get the sleep mode status to decide if it's okay to proceed with the sleep, use the [[API]]
```c
eSleepModeStatus eTaskConfirmSleepModeStatus( void );
```
- This function will return ==eNoTasksWaitingTimeout== that allow the MCU to remain in the deep sleep state indefinitely if the 2 following conditions are true
	- [[Software Timer]] are not being used => No execution of timer callback function at any time in the future.
	- All the application tasks are either in Suspended state or in the Blocked state with the timeout value to be ==portMAX_DELAY==..
- To avoid race condition, ==scheduler is suspended before portSUPPRESS_TICKS_AND_SLEEP() is called and resumed when portSUPPRESS_TICKS_AND_SLEEP() completes.
	- It is necessary for the ==portSUPPRESS_TICKS_AND_SLEEP()== function to create a small critical section between the timer being stopped and the sleep mode being entered to ensure it's ok to proceed into the sleep mode.
### 2. API
- The [[FreeRTOS]] provides us 2 other interface functions, allowing the application writer to add additional steps before and after the MCU is placed into the low power state.
-  Configure the system parameters to reduce the system power consumption, such as turning off the peripheral clocks, reducing the system frequency, ...
```c
configPRE_SLEEP_PROCESSING( xExpectedIdleTime )
```
- Restore the system's main frequency and peripheral function after exiting the low power mode
```c
configPOST_SLEEP_PROCESSING( xExpectedIdleTime )
```
- Here is the example of using the low power mode
```c
/* First define the portSUPPRESS_TICKS_AND_SLEEP() macro. The parameter is the time, in ticks, until the kernel next needs to execute. */

#define portSUPPRESS_TICKS_AND_SLEEP( xIdleTime ) vApplicationSleep( xIdleTime )

/* Define the function that is called by portSUPPRESS_TICKS_AND_SLEEP(). */
void vApplicationSleep( TickType_t xExpectedIdleTime )
{
	unsigned long ulLowPowerTimeBeforeSleep, ulLowPowerTimeAfterSleep;
	eSleepModeStatus eSleepStatus;
	
	/* Read the current time from a time source that will remain operational
	while the microcontroller is in a low power state. */
	ulLowPowerTimeBeforeSleep = ulGetExternalTime();
	
	/* Stop the timer that is generating the tick interrupt. */
	prvStopTickInterruptTimer();
	
	/* Enter a critical section that will not effect interrupts bringing the MCU 
	out of sleep mode. */
	disable_interrupts();
	
	/* Ensure it is still ok to enter the sleep mode. */
	eSleepStatus = eTaskConfirmSleepModeStatus();
	
	if( eSleepStatus == eAbortSleep ) {
	/* A task has been moved out of the Blocked state since this macro was 
	executed, or a context siwth is being held pending. Do not enter a sleep 
	state. Restart the tick and exit the critical section. */
		prvStartTickInterruptTimer();
		
		enable_interrupts();
	}
	else
	{
		if( eSleepStatus == eNoTasksWaitingTimeout )
		{
			/* It is not necessary to configure an interrupt to bring the 
			microcontroller out of its low power state at a fixed time in the 
			future. */
			prvSleep();
		}
		else
		{
			/* Configure an interrupt to bring the microcontroller out of 
			its low power state at the time the kernel next needs to 
			execute. The interrupt must be generated from a source that 
			remains operational when the microcontroller is in a low power 
			state. */
			vSetWakeTimeInterrupt( xExpectedIdleTime );
			
			/* Enter the low power state. */
			prvSleep();
			
			/* Determine how long the microcontroller was actually in a low 
			power state for, which will be less than xExpectedIdleTime if the 
			microcontroller was brought out of low power mode by an interrupt 
			other than that configured by the vSetWakeTimeInterrupt() call. Note 
			that the scheduler is suspended before 
			portSUPPRESS_TICKS_AND_SLEEP() is called, and resumed when 
			portSUPPRESS_TICKS_AND_SLEEP() returns. Therefore no other tasks 
			will execute until this function completes. */
			ulLowPowerTimeAfterSleep = ulGetExternalTime();
			
			/* Correct the kernels tick count to account for the time the 
			microcontroller spent in its low power state. */
			vTaskStepTick( ulLowPowerTimeAfterSleep - ulLowPowerTimeBeforeSleep
			); 
		}
			
		/* Exit the critical section - it might be possible to do this 
		immediately after the prvSleep() calls. */
		enable_interrupts();
		
		/* Restart the timer that is generating the tick interrupt. */
		prvStartTickInterruptTimer();
	}
}
```