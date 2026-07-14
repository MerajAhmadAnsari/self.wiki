
***
# Create LL API project in STM32IDE from scratch
* create empty project
* Add following dependencies in Properties -> C/C++General -> Includes ->Filesystem -
```
Drivers\CMSIS\Include
Drivers\CMSIS\Device\ST\STM32L4xx\Include
Drivers\STM32L4xx_HAL_Driver\Inc
```

* Include device specific syembols Properties -> C/C++General -> Symbols -
```
USE_FULL_LL_DRIVERS
STM32<Series id><3 digit identifier>xE  // e.g - STM32F411xE
```

# CubeMx
## Pinout view indication
* Green:A pin is selected for use with a specific peripheral and the peripheral is enabled.
* Yellow: A pin is available for a peripheral, but the peripheral itself is not enabled, meaning it's not currently active.
* Red: The pin is not available for the selected peripheral function due to conflicts or limitations. It cannot be configured in that way.

# Pull Up/down Register
* Use these registers to ensure that pin is not in floating mode 
* Pull-up resistors are resistors which are used to ensure that a wire is pulled to a high logical level in the absence of an input signal.
* Pull-down resistors work in the same manner as pull-up resistors, except that they pull the pin to a logical low value.

# Open drain
* Pin can be pulled down to LOW and not high. 
* If pin is not low then it main be floating high. To make it high use pull up register

# Vdd(Vd)
* positive supply known as voltage at drain
* usually logical high(1.8V, 3.3V, 5V)
* poor vdd can create timing errors

# Vss(Vs)
* negative or ground supply known as voltage at source
* usually logical low(GND 0V)
* poor vss will create noise and data corruption

# VBat
* used to power peripherals on battery domain like RTC
* if there is no battery then VBat pin is connected to Vdd

# difference between oscillator and crystal
* external clocks(like LSE) is powered by external crystal but internal clock(like LSI) is powered by RC oscillator
* External crystal is precise(very less deviation because of temperature, aging etc...) and costly but RC oscillator is not so much precise but cheap
* putting external crystal inside silicon wafer is impossible so that is why OEM put RC oscillator 
 
# IWDG
* compute timeout
```
 timeout = ((prescaler) * (reload value + 1)) / LSI freq
```

# Systick
* Arm processor core peripherals so no Clock configuration is needed. Always SYSCLK is used
* 24 bit(2^24 = 16777218. from 0x000000 to 0xFFFFFF) down timer used mostly by RTOS
* No need to enable interrupt because systick is exception not interrupt(user can set the priority)

## Registers
* STK_CTRL
* STK_LOAD
* STK_VAL
* STK_CALIB

## delay computation when you have load value
```
for 16 MHz mcu,
16000000 cycles in 1 second
1 cycle in 1/16000000 = 62.5ns = 62.5x10^9 sec
if we want delay for 10 cycles then we will load 9 in register then total delay will be 10x62.5x10^9 sec = 625ns
```

## load register value computation when you have delay
```
Delay(in seconds) = NumOfTick/SYSCLK

for 1ms(0.001sec) delay,
N(NumOfTick) =  0.001x16000000 = 16000
```
## Helper API to config SYSTICK
### CMSIS API
* Use default CMSIS API - SysTick_Config(N)
```
 eg  SysTick_Config(16000) // 16Mhz mcu speed/16000 = 1000 hz =  1 msec delay
```
* Also set NVIC_SetPriority(SYSTick_IRQn, <priority>) to enable interrupt priority
* Handle interrupt it in-
```
 void Systick_Handler(void) {
    // do whatever you want to do
    // like increment counter etc
 }
```
### Low level API
```
Register configuration Sequence
 Program reload value--> Clear current counter---> Status register
```
* LL_InitTick(<system core clock freq>, <N>) - only configure systick
* LL_SYSTICK_EnableIT() - enable systick interrupt(also set the NVIC_SetPriority(...))
* LL_mDelay(<delay time>) - used in pollin gmode to halt the system for some time

### HAL
* In case of systick, HAL maintains "uwTick" counter(time)
* By default HAL configure systick by calling HAL_InitTick(<tick priority>) for 1 ms from HAL_Init()To configure Systick and its interrupt priority 
* HAL_Delay(Delay) - block the execution for "Delay" duration in polling mode. Depends on Systick global counter increment inside interrupt handler
* HAL_GetTick() - get the global counter
* HAL_IncTick() - increment the global counter
* HAL_SuspendTick()/Hal_ResumeTick() - enable/disable interrupt
* When the systick timer is expired then following exception handler is called by MCU-
```
void SysTick_Handler(void) {
HAL_IncTick();                            ------> Increment global systick counter "uwTick"
HAL_SYSTICK_IRQHandler();                 -------> HAL way!! It will automatically call HAL_SYSTICK_Callback()
}
```
### HAL low level(cortex m level api)
* HAL_SYSTICK_Config(<tick number>) 
> set the systick "RELOAD" value(SysTick->LOAD) and
> enable systick interrupt by setting "TICKINT" bit and
> start the systick counter
```
e.g - HAL_Systick(SystemCoreClock/10000) -> 100 msec tick if system clock is 10Mhz
```

* HAL_SYSTICK_CLKSourceConfig(SYSTICK_CLKSOURCE_HCLK or SYSTICK_CLKSOURCE_HCLK_DIV8) - HCLK is chosen to ensure high precision clock source set
* SysTick_IRQn exception configuration  - HAL_NVIC_SetPriority(SysTick_IRQn, 0, 0)

* Systick is mandatory for RTOS and other HAL modules(usually 1 millisecond) so avoid putting code which will take too much time to execute(otherwise other modules will not work properly)
* HAL_Delay() is also systick dependent
* To suspend the system time base generation use HAL_SuspendTick() and to resume use HAL_ResumeTick()
* It is better to use LPTIM as a system time generator other than Systick

# LCD
## 128x32 LCD((Hitachi UC1701 controller))
* How to update data-
1. Compute global constants-
```
define lcd width and height
define lcd pages_row
compute pages = height/pages_row
compute cmd_addr = (0x3E << 1)
compute data_addr = (0x3F << 1)
 
define font_width
define font_height
define space 1
compute char_advance =  font_width + space
define font char array  - sample 'A' {0x7E, 0x11, 0x11, 0x7E}

define cursor structure with page and col
```
2. define API
```
I2C_SEND_CMD - HAL_I2C_Master_Transmit(<pI2cHandle>, cmd_addr, <pCmd>, 1, HAL_MAX_DELAY)
I2C_SEND_DATA - HAL_I2C_Master_Transmit(<pI2cHandle>, data_addr , <pData>, 1, HAL_MAX_DELAY)
SET_CURSOR(PAGE, COL) -  cursor.page = page, I2C_SEND_CMD(OxB0 | page), cursor.col = col, I2C_SEND_CMD(Ox10 | (col>>4)) and  I2C_SEND_CMD(Ox10 | (col * 0x0F))
CLEAR_SCREEN - for all pages and column - set cursor and write 0x00 data 
CLEAR_LINE - create API
CLEAR_CHAR - create API. for text glyph pick the font array value and for all array elemnts,  send them as data
```
3. Init seq
```
init_seq() - sen dcommand -
	-system reset 0xE2
	 adc normal 0xA0
	 com output scan 0xC8
	 lcd bias 0xA2 (1/9 bias)
	 power - booster/regulator on
	 set booster ratio(0xF8) with value 0x00 in next command
	 set contrast 0x81 with any value (like 0x17) in next command
	 turn display on 0xAF
	 
	-clear screen
	-set cursor to 0, 0

write data and command by using I2C API
```
## 16x2 LCD(Hitachi HD4478 controller)
### Pins description
* Ground(0V)
* Supply(4.7-5.3V)
* Contrast adjustment
* RS - Command Register - Low, Data register - high
* RW Write(Low)/Read(high)
* EN - (en = 0 to execute instruction and then en = 1 for some milli sec and then again en = 0)
* D0 to D7 eight data pins
* A - Backlight VCC(5V)
* K - Backlight Ground(0V)

### Command Register
* stores the command given to LCD like clear screen, move cursor etc.
* Important command
```
Sr.No.    Hex Code            Command to LCD instruction Register
1          01                  Clear display screen
2          02                  Return home
3          04                  Decrement cursor (shift cursor to left)
4          06                  Increment cursor (shift cursor to right)
5          05                  Shift display right
6          07                  Shift display left
7          08                  Display off, cursor off
8          0A                  Display off, cursor on
9          0C                  Display on, cursor off
10         0E                  Display on, cursor blinking
11         0F                  Display on, cursor blinking
12         10                  Shift cursor position to left
13         14                  Shift cursor position to right
14         18                  Shift the entire display to the left
15         1C                  Shift the entire display to the right
16         80                  Force cursor to beginning ( 1st line)
17         C0                  Force cursor to beginning ( 2nd line)
18         38                  2 lines and 5×7 matrix
```

### Data Register
* Stores the data(ASCII values) displayed on screen
* Write data to data register where it is processed and then displayed on screen
* CG-RAM  size  is  64  byte  providing  the  option  of  creating
eight characters at a time. Each character is eight byte in size.
* CG-RAM  address  starts  from  0x40(Hexadecimal)  or  64  in  decimal. Write custom characters staring from that address

### RM board specific LCD interfacing
```
GPIO Pin  Pin function  Device
PB0        GPIO  LCD_DATA_4
PB1        GPIO  LCD_DATA_5
PB2        GPIO  LCD_DATA_6
PB3        GPIO  LCD_DATA_7
PB4        GPIO  LCD_RS
PB5        GPIO  LCD_RW
PB8        GPIO  LCD_EN
```

# Clock tree and RCC
* RCC manages the different kind of reset, and generates all clocks for the bus and peripherals.
* The low-speed oscillator(mostly LSE) is used to drive the Real Time Clock (RTC) and the Independent Watchdog (IWDT) peripheral
* clocks uses Phase-Locked Loops (PLL for increase) and prescalers(for decrease) to increase/decrease the source frequency as per need
* Not necessarily but mostly on stm32 boards,  MCO pin of stlink is used as external clock source
* RCC peripheral is responsible for mcu clock configuration

## HAL_RCC
* HAL_RCC module provide API and configure them by using(CubeMx generates "void SystemClock_Config(void){.....}") -
> RCC_OscInitTypeDef/HAL_RCC_OscConfig() - configure oscillator source from the clock LSE/LSI/HSE/HSI
> RCC_ClkInitTypeDef/HAL_RCC_ClockConfig() - configure clock source for System Clock Switch(SWCLK), AHB and APB
* HAL_RCC_GetSysClockFreq() used to get SYSCLK frequency but return frequency based on selected oscillator and may be wrong if external oscillator is being used
* SystemCoreClock CMSIS global variable is also used to get core clock frequency.
* SYSCLK is the output of the clock multiplexer, which is clocked by clock sources such as HSI, HSE or PLLCLK. HCLK is then derived from SYSCLK, but by a prescaler of 1:1...1:512.


## Reset
### System reset
* sets all registers to their reset values except the reset flags in RCC_CSR, and the registers in the backup domain
### Power Reset 
* happens when - BOR + exiting Standby mode +exiting Shutdown mode
* no backup domain register reset
### Backup domain reset
* a VDD or VBAT power fresh turn on
* a software reset, triggered by setting BDRST bit RCC_BDCR

## Clock Security System (CSS)
* use to detect external HSE malfunction and noticed through the cortex-M NMI exception(no one can disable it)
* enable CSS by calling
```
 HAL_RCC_EnableCSS();

 and providing NMI  exception handler 

 void NMI_Handler(void) {
   HAL_RCC_NMI_IRQHandler();
 }
```
* handle HSE failure in callback 
```
void HAL_RCC_CSSCallback(void) {
//HSE failed, now take proper actions
}
```
* when HSE malfunctioned------> MCU-----> select HSI automatically

# RTC
* RTC timing calculation is decided by fck_apre and fck_spre-
```
fCK_APRE = fRTCCLK / (PREDIV_A  + 1)                            // PREDIV_A Range 0x00 to 0x7F(127)
fCK_SPRE = fRTCCLK / ((PREDIV_A  + 1) * (PREDIV_S  + 1))        // PREDIV_S Range 0x00 to 0x7FFF(32767)
```
* for 1 Hz RTC use below formula
```
PREDIV_A = 0x7f(127)
PREDIV_A = 0xff(255)
LSE      = 32768

fCK_SPRE = 32768/((127+1)*(255+1)) = 32768/32768 = 1 Hz(1 Sec)
```

* default config sequence
```
category|                               |                HAL                                |              LL                                      |
---------------------------------------------------------------------------------------------------------------------------------------------------|
 PWR    | enable rtc  peripheral clock  | __HAL_RCC_PWR_CLK_ENABLE();                       |LL_APB1_GRP1_EnableClock(LL_APB1_GRP1_PERIPH_PWR);    |                  
 PWR    | enable backup access          | HAL_PWR_EnableBkUpAccess                          |LL_PWR_EnableBkUpAccess();                            |
---------------------------------------------------------------------------------------------------------------------------------------------------|
 RCC    | select oscillator probably LSE| fill RCC_OscInitStruct                            | LL_RCC_LSE_Enable();                                 |
 RCC    |                               |& HAL_RCC_OscConfig(&RCC_OscInitStruct)            | & while (LL_RCC_LSE_IsReady() != 1)                  | 
---------------------------------------------------------------------------------------------------------------------------------------------------|
 RCC    | choose clock source maybe LSE | fill PeriphClkInitStruct                          | LL_RCC_SetRTCClockSource(LL_RCC_RTC_CLKSOURCE_LSE);  |
        |                               | & HAL_RCCEx_PeriphCLKConfig(&PeriphClkInitStruct) |                                                      |
---------------------------------------------------------------------------------------------------------------------------------------------------|
 RTC    | enable rtc  clock             | __HAL_RCC_RTC_ENABLE();                            | LL_RCC_EnableRTC();                                 |
---------------------------------------------------------------------------------------------------------------------------------------------------|
 RTC    |  disable write protection     |                    NA                              | LL_RTC_DisableWriteProtection(RTC);                 | 
 RTC    |  enter/wait  rtc init mode    |                    NA                              | LL_RTC_EnableInitMode(RTC);                         |
 RTC    |                               |                                                    | & while (LL_RTC_IsActiveFlag_INIT(RTC) == 0);       |
 RTC    |  configure asynch and sync    |                                                    | LL_RTC_SetAsynchPrescaler(RTC, 127)                 |
 RTC    |  prescalor based on the board |                                                    | LL_RTC_SetSynchPrescaler(RTC, 255);                 |
 RTC    |  set time format              |                    NA                              | LL_RTC_SetHourFormat(RTC, LL_RTC_HOURFORMAT_24HOUR);|       
 RTC    |   initialize RTC              | fill RTC_HandleTypeDef & HAL_RTC_Init(&hrtc)       |           NA                                        |
 RTC    |   exit rtc init mode          |                    NA                              | LL_RTC_DisableInitMode(RTC);                        |
 RTC    |   enable write protection     |                    NA                              | LL_RTC_EnableWriteProtection(RTC);                  |
---------------------------------------------------------------------------------------------------------------------------------------------------|
 RTC    |  disable write protection     |                    NA                              | LL_RTC_DisableWriteProtection(RTC);                 |
 RTC    |  enter/wait  rtc init mode    |                    NA                              | LL_RTC_EnableInitMode(RTC);                         |
 RTC    |                               |                                                    | & while (LL_RTC_IsActiveFlag_INIT(RTC) == 0);       |
 RTC    |  set time                     |  fill RTC_TimeTypeDef & HAL_RTC_SetTime()          |LL_RTC_TIME_Config(RTC, LL_RTC_TIME_FORMAT_AM_OR_24, |
 RTC    |                               |                                                    |                        LL_RTC_CONVERT_BIN2BCD(12),  |
 RTC    |                               |                                                    |                        LL_RTC_CONVERT_BIN2BCD(0),   |
 RTC    |                               |                                                    |                        LL_RTC_CONVERT_BIN2BCD(0));  |
----------------------------------------------------------------------------------------------------------------------------------------------------|
 RTC     |  set date/weekday            |  fill RTC_DateTypeDef & HAL_RTC_SetDate()          |LL_RTC_DATE_Config(RTC,                               | 
 RTC     |                              |                                                    |                   LL_RTC_CONVERT_BIN2BCD(1),// Monday|
 RTC     |                              |                                                    |                   LL_RTC_CONVERT_BIN2BCD(2),// Feb   |
 RTC     |                              |                                                    |                   LL_RTC_CONVERT_BIN2BCD(9),// Day   |
 RTC     |                              |                                                    |                   LL_RTC_CONVERT_BIN2BCD(26));// Year|
 RTC     | exit rtc  init mode          |                   NA                               | LL_RTC_DisableInitMode(RTC);                         |
 RTC     | enable write protection      |                   NA                               | LL_RTC_EnableWriteProtection(RTC);                   |
--------------------------------------------------------------------------------------------------------------------------------------------------------- |
```

## Temperature and PPM error relationship
* Theoretically(only in theory), in best case at 25 degree celsius deviation will be 0 PPM
* with temperature change PPM will also change and ppm error will be calculated as -
```
   PPM Error = k(T_current_temp - T_turnover_temp)**2
   where T_turnover_temp is 25 degree celsius and k is stability coefficient usually is ~-0.034ppm/C(always check crystal data sheet)

e.g. at 40 degree celsius, 
                 PPM Error = (-0.034) * (40 - 25)**2 
                           = (-0.034) * (15)**2 
                           = (-0.034) * (225)
                           ~= -7.65 PPM
```

* PPM Error will decide whether RTC is goin gslow or fast
```
         PPM Error is +ve ===> clock is fast 
         PPM Error is -ve ===> clock is slow 
```

## Time drift calculation for crystal
* If PPM is less then drift will be less.
* Usually normal quality LSE(32,768 Hz) have 20 PPM drift
* Always check temperature and  frequency curve of crystal. For 32,768 Hz crystal, curve has peak at ~25 degree celsius and 0 ppm drift then curve goes for all temperature and this indicate that for any temperature frequency will go down and so is time.

* Standard calculation of drift for a crystal at factory(lets assume standard drift is +-20ppm)-
```
 Drift(in seconds) = T( number of seconds in duration) * (PPM/1000000)

e.g. If PPM is +-20PPM then to calculate drift in a day, T= 86400 seconds

     Drift(in seconds in day) = 86400 * (20/1000000) 
                              = 86400 * 0.00002 
                              ~= 1.728 second

     so drift in month  will be 1.728 * 30 ~= 52.6 seconds

 So in short normal LSE crystal will anyways suffer some drift!!
``` 
* Temperature drive drift at 40 degree for a crystal in field(lets assume standard drift is +-20ppm)-
```
(a)temperature enduced drift error(Temp_enduced_PPM_Error) = k(T_current_temp - T_turnover_temp)**2
                                           = (-0.034) * (40 - 25)**2 
                                           ~ -7.65 PPM

(b) To compute actual drift at 40 degree in a day, use below formula-

         Drift_at_temp(in seconds) = T(number of seconds in duration) * ((Standard_PPM + Temp_enduced_PPM_Error)/1000000)
                                   = 86400 * ( (20 + 7)/1000000)
                                   = 86400 * ( (27)/1000000)
                                   = 86400 * ( (27)/1000000)
                                   = 86400 * 0.000027
                                   = ~2.3328 second drift per day (which is high from standard deviation at factory :  1.728 second)
                                   

e.g. If PPM is +-20PPM then to calculate drift in a day, T= 86400 seconds

     Drift(in seconds in day) = 86400 * (20/1000000) 
                              = 86400 * 0.00002 
                              ~= 1.728 second

     so drift in month  will be 1.728 * 30 ~= 52.6 seconds

 So in short normal LSE crystal will anyways suffer some drift!!
```

## how to calibrate by using API
* API can accept pulses to correct the time and not PPM, so we need to change PPM error to pulses
* for 32768 Hz crystal, total pulses in 32 second window will be 32 * 32768 =  1,048,576 pulses
* In 1 pulse, API can correct 1/1,048,576 ~= 0.9536 PPM (this is also publised in stm32 reference document)
* CALM - To reduce the RTC, LL API exposes CALM(calibration minus register). User can set the desired value of pulses to slow down the RTC in this register. Max  decrease -487.1 ppm. 
* CALP - If clock is running slow then API can slow it down more by setting pulses in CALM so stm32 intriduce another register CALP(max range 0-511, 512  pulse ie 512 * 0.953 = max increase488.5 PPM). API can first set the CALP to increase the RTC speed and then use CALM to reduce it as per need.

```

 use temperature and compute PPM Error
                               +ve(clock too fast)--->RESET, CALM value = Target_PPM/0.9537
 check whether PPM Error is
                               -ve(clock too slow)--->SET,   CALM value = (488.5 - Target_PPM)/0.9537
 
```


## Very important point-
* Before initializing or setting date/time in RTC, make sure to to follow below sequence(otherwise configuration will fail silently)-
```
     disable PWR bkp access
            disable write protection
                       enter init mode
                            // Do
                           // your 
                           // task
                        exit init mode
           enable write protection
    wait for syncro
    enable PWR bkp access
```

* It is critical to call HAL_RTC_GetDate() after HAL_RTC_GetTime()
```
HAL_RTC_GetTime()  // might freeze register during midnight
HAL_RTC_GetDate() // this call will unfreeze time registers
```

# Interrupt Handling
* Although vector table contains address of handler routines. By convention vector table start at 0x0000 0000 in all cortex-M MCU. Usually vector table is placed at internal flash which is started at address 0x0800 0000 and aliased to address 0x0000 0000 at the boot time.
* Developer can choose any name of ISR(need to change in internally generated startup file too)
*  At the time of boot up, Reset, NMI and Hardfault are enabled by default. Rest are disabled and need to enable based on the use case
## HAL
* Following are the steps to enable and handle Interrupt coming on EXTI line-
1. Enable the GPIO -
```
  /*Configure GPIO pin : USER_BUTTON_Pin */
  GPIO_InitStruct.Pin = USER_BUTTON_Pin;
  GPIO_InitStruct.Mode = GPIO_MODE_IT_RISING|GPIO_MODE_IT_FALLING;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  HAL_GPIO_Init(USER_BUTTON_GPIO_Port, &GPIO_InitStruct);
```
2. To enable the NVIC
```
void HAL_NVIC_EnableIRQ(IRQn_Type IRQn); //IRQn is defined in stm32<board identifier>xx.h(e.g - stm32u575xx.h)
```

3. Enable the corresponding EXTI line
4. To handle the EXTI callback and clear the EXTI line-
```
void EXTI<IRQn>_IRQHandler(void)
{
   //handle use case
   // check reference manual but better way is to call 
   // HAL_GPIO_EXTI_IRQHandler(<GPIO_PIN_NUMBER>);
   // and  HAL will clear the EXTI line and call user side callback
   // based on the rising or falling edge
   //void HAL_GPIO_EXTI_Rising_Callback(uint16_t GPIO_PIN_NUMBER) or 
   //void HAL_GPIO_EXTI_Falling_Callback(uint16_t GPIO_PIN_NUMBER) 
}
```

## LL
* [TBD]

# Timer
* known as Timer when internal clock is used
* known as counter when external clock is used
* can be driven by another "master" timer
* counting speed can be reduced by pre-scaler
* maximum clock speed depends on the bus it is connected
* Prescaler - divide the timer clock by range 1-65535(max 16 bit)

## Timer can be used as 
1. time base generator - Timer will run untill it reaches the value specified in ARR. very simple and it does not use any pin.
2. Input Capture Mode(ICM-Measure signal) to capture freq of external event(connect external component output to timer input pin and when specific event is received by timer input pin then timer will note the current timer value). Once input event is occourred then timer will copy its current value in Capture/Compare Register(CCR)
3. Output Compare Mode(OCM- Generate signal) to create/control external signal. Used value configured in CCR and once the timer value is exactly same as CCR value(even though ARR value is still not reached) then timer will change the output value of attached pin. It is subset of time base generator because user want to do anything when CCR value is reached but ARR is not
4. One Pulse Mode (OPM)
5. To generate PWM

## Timer categories
1. Basic timer - 16 bit time base generator. do not have i/o pins and can be used as "master" timer for others. not available in all stm32 portfolio
2. General purpose timer - 16/32 bit timers used in ICM, OCM, OPM etc. Can work as basic timer
3. Advanced timer - like general purpose timer + some advance motor control and digital poer conversions application
4. High resolution timer(HRTIM) - high accuracy timer
5. Low power timer(LPTIM) - able to run in low power mode(except standby mode) and used as pulse counter. Can wake-up the system from low power modes.

## Timer Channels
1. Independent timer sub unit inside a timer. each channel share the same timer base but can work independently
2. A timer can have multiple channels => 1 timer can be used to control multiple timer operations independently
3. Each channel will have its own CCR, mode configuration and output pin

## Important registers
1. TIMx_CNT - 32/16 bit. current counter value. Counter is up by default but can be configured on down mode also
2. TIMx_ARR - timer raises a flag and restart counter when counter value matches value in ARR reg
3. TIMx_PSC - slows down the counting speed
```
                                                         _____ APB1 Prescaler---------------->TIMx_PSC----------------->TIMx_CNT
                                                        |      (divider-1,2,...16)       (divider-1,2,...65535)
                                                        |
SYSCLK-----> AHB Prescaler-------------->HCLK----------->
            (divider-1,2,...512)  (divider-1,2,...256)  |
                                                        |_____ APB2 Prescaler-------------------->TIMx_PSC------------>TIMx_CNT
                                                             (divider-1,2,...16)               (divider-1,2,...65535)
```
## Update event(counter expiry) time
```
For base timer -  
          update event(in Hz) = (Timer or APBX clk)/[(Prescaler or TIM_PSC +1)* (Period or TIM_ARR + 1)]
e.g. lets say-
timer clock = APB1 clock    = 48MHZ
Prescaler   = TIM_PSC value = 47999 + 1 
Period      = TIM_ARR value = 499 + 1 

Update event time = (48,000,000)/((47999 + 1) * (499 + 1))
                  = (48,000,000)/((48000) * (500))
                  = (48,000,000)/(24,000,000)
                  = 2Hz
                  = 0.5 s


For Advanced timer -  update event or when counter flag will be raised = (Timer or APBX clk)/[(Prescaler or TIM_PSC +1)* (Period or TIM_ARR + 1)* (Repetition counter + 1)]
```
## Steps to config Timer
### HAL API-
* Simple timer is referenced by **TIM_HandleTypeDef** and **TIM_Base_InitTypeDef**

### LL API-
#### Basic timer
* timer config
```
1. enable clock access to timer peripheral
2. set the pre-scaler
3. set ARR value
4. enable timer
```

* timer expiry check
```
5. check timer expiry flag
6. clear expiry flag so that timer can run again
```

#### Output compare mode timer
* Idea is to connect give output to external channel whenever timer is getting invalidated
* find the GPIO channel where timer output want to be redirected
* timer config
```
1. enable clock access to timer peripheral
2. set the pre-scaler
3. set ARR value
4. set output comapre mode
5. enable channel where do you want to redirect timer output
6. reset counter
7. enable timer
```

* GPIO configuration to automatic receive timer expiry high output
```
1. Enable GPIO clock
2. set GPIO mode alternate
3. set Alternate function if GPIO support receiving of timer output
```

#### Input Capture compare mode timer

# DMA(Generic info, vary based on board)
* Why DMA - Without DMA for every data transfer(from peripherals to memory) MCU Core need to be involved causing unnecessary slowness.
* DMA works -
1. as master. It has 2 master interface connected to AHB, one for memory and one for peripherals
2. as slave(AHB connection used to program DMA by other master like CPU)
* To manage access of same peripheral between DMA and MCU Core(remember both works as master), BusMatrix is used.
* 2 way data transfer from peripheral<---->Memory
## channels
* independent and programmable channels(request source) allowing bi-directional data flow. Request source and channel has 1-1 mapping generally
* each channel is associated with fix number of peripherals(UART, TIM etc) but only one peripherals will be active at a time. 
* check data sheet to know about peripherals and channel mapping
```
                                --------------------AHB  BUS-------------------
                                                  |
                                               Bi-|Directional comm
                                                  |                
                               _________________SLAVE PORT______________________
     _______________________    |                                                |                         .
       Req source_1  ------>|   |                                                |   Bi-Directional comm   .
       Req source_2  ------>|   |      REQ_Line_1|---->   channel_1------->  PER | ----------------------  .
                            |   |                |                |------->  MEM | ----------------------  .                       .
          .....             |   |                |-----> channel_2------->  PER  |                         .
       Req source_n  ------>|   |                |----->          |-------> MEM  |                         A
       SW_REQ  ------>      |   |                |------>channel_n               |                         H
       _____________________|   |                                                |                         B
                                |                                                |                         B
     _______________________    |                                                |                         u
       Req source_1  ------>|   |                                                |                         s
       Req source_2  ------>|   |      REQ_Line_2|---->   channel_1------->  PER |                         .
                            |   |                |                |------->  MEM |                         .
          .....             |   |                |-----> channel_2               |                         .
       Req source_n  ------>|   |                |----->                         |                         .                          
       SW_REQ  ------>      |   |                |------>channel_n               |                         .
       _____________________|   |                                                |                         .
     _______________________    |                                                |                         .
       Req source_1  ------>|   |                                                |
       Req source_2  ------>|   |      REQ_Line_N|---->   channel_1------->  PER |
                            |   |                |                |------->  MEM |
          .....             |   |                |-----> channel_2               |
       Req source_n  ------>|   |                |----->                         |                            
       SW_REQ  ------>      |   |                |------>channel_n               |
       _____________________|   |                                                |
                                ________________________________________________

```
## data structure
* struct - DMA_HandleTypeDef
* HAL_StatusTypeDef HAL_DMA_Start(DMA_HandleTypeDef *hdma, uint32_t SrcAddress, uint32_t DstAddress, uint32_t DataLength)

## Data transfer
### Data transfer in polling mode-
* (a)setup memory and peripheral address + (b)specify amount of data to be transfer + (c)arm DMA + (d)enable DMA mode on peripherals
* HAL_DMA_Start API will handle above 3 points but user need to enable DMA mode in peripherals

### Data transfer in interrupt mode-


# ADC
* ADC2 and ADC3 are not available on STM32F401xB/C and STM32F401xD/E
* 12 bit ADC. It has 19 multiplexed channel allowing to measure Fromm 16 external sources, 3 are used in board(temp sensor, pot and VBat)
* Configurable resolution - 12 bit, 10 bit, 8 bit, 6bit
* single and continuous conversion mode
* channel wise configurable sampling time
* A/D channel conversion can be done in scan, continuous or discontinuous  mode
* 4 injected(priority) and 16 regular channels 


* Few things we need to keep in mind-
1. Sampling cycles
2. Resolution of the conversion - Bit conversion bit selection
3. Scan mode
4. EOC selection
5. ADC conversion on/off

* If more than one ADC channels are selected then we need to configure channel data read sequence in ADC_SQR<x>

## Calculation of minimum time to get accurate ADC reading
* Minimum time to completely charge capicitor for computing ADC is defined by "RC Time constant"
```
R = 100 Kohm
C = 5 pf
minimum time to completly charge capicitor = 100 Kohm * 5 pf = 100,000 ohm * 0.000,000,000,005 f = 0.5 micro sec
```

* To get the time to accuratly do the 12 bit ADC conversion value use the formula = 9 * R<Sensor impedence> * C<Sampling capicitor>
```
R = 100 Kohm
C = 5 pf
time for conversion = 9*R*C = 0.5 micro sec * 9 = 4.5 micro second ~ 5 micro second(as safe value)
```

* ADC use cycle to convert signal not time so to calculate formula is, ADC conversion cycle count = 1 cycle count time * minimum 12 bit ADC conversion time
```
MCU speed = 80MHz
so 1 cycle time = I/MCU speed = 1/80MHz = 1/80,000,000 = 12.5ns
so 1 ns = 1/12.5 cycle
so cycles needed for 5 micro sec<5000ns> = 5000/12.5 = 400 cycles ~= but ususally we put 640.5 cycle for better accuracy
```

# USART
* Supports synchronous 1-way communication and half duplex single wire communication
* Offers full duplex data exchange with external equipment compliant to NRZ asynchronous serial data protocol. Developed by Intel
* Supports also LIN, SIR(smart card protocol and infra red data association) and modem applications(CTS/RTS).
* Allows multiprocessor communication
* No clock is needed but 1 Rx, 1 Tx and 1 Gnd is needed
* fully duplex and asynchronous 
* programmable data word length(8 or 9 bits)
* Parity control support and interrupt control

## Bare Metal Registers
### USART_SR(status register) 
* Contains TXE(Tx buffer empty) and RXNE(Rx not empty) to handle data transmission or receiving
### USART_DR
* Composition of-
1. TDR(transmit data register)
2. RDR(Receiver data register)

### USART_BRR
* configure clock speed

### USART_GTPR
### USART_CR1
* Control the data buffer

### USART_CR2
### USART_CR3

### Algo

1. Enable RCC for usart
2. Enable °alternate function" gpio pins responsible for usart
3. Enable alternate function in gpio alternate function register
4. Set usart BRR by calculating mantissa and fraction-
```
USARTDIV = fck/(8 * (2 - SAMPLING_VALUE) * Tx/Rx baud)

                 ____________________________
                 |
                 | 1 if sampling is 8
Sampling value = |
                 | 0 if sampling is 16
                 |____________________________
```
5. USARTDIV will be floating point result - x.y (e.g. - 104.28). Compute mantissa(12 bit) and fraction (4 bits).
6. For mantissa(12 bits), pick the "x" part(e.g. 104)
7. Compute fraction(4 bits) by using "y" part and below formula-
```
                 ____________________________________________________________________________________
                 |
                 | round off(y * 8)    if sampling is 8.  If result is 2.88 then use 3
Fraction value = |
                 | round off(y * 16)   if sampling is 16. If result is 4.2 then use 4
                 |____________________________________________________________________________________

```
Set usart CR1
6. Set usart 
7. Send data
8. Receive data

## HAL based customization
* Configuration data structure is(It will be vary based on the mcu)-
```
typedef struct {
       USART_TypeDef *Instance;                  /* UART registers base address */
       UART_InitTypeDef Init;                    /* UART communication parameters */
       UART_AdvFeatureInitTypeDef AdvancedInit;  /* UART Advanced Features initialization parameters */
       uint8_t *pTxBuffPtr;                      /* Pointer to UART Tx transfer Buffer */
       uint16_t TxXferSize;                      /* UART Tx Transfer size */
       uint16_t TxXferCount;                     /* UART Tx Transfer Counter */
       uint8_t *pRxBuffPtr;                      /* Pointer to UART Rx transfer Buffer */
       uint16_t RxXferSize;                      /* UART Rx Transfer size */
       uint16_t RxXferCount;                     /* UART Rx Transfer Counter */
       DMA_HandleTypeDef *hdmatx;                /* UART Tx DMA Handle parameters */
       DMA_HandleTypeDef *hdmarx;                /* UART Rx DMA Handle parameters */
       HAL_LockTypeDef Lock;                     /* Locking object */
       __IO HAL_UART_StateTypeDef State;         /* UART communication state */
       __IO HAL_UART_ErrorTypeDef ErrorCode;     /* UART Error code */
} UART_HandleTypeDef;
```
* HAL_UART_Init() internally called ----> HAL_UART_MspInit() to configure corresponding GPIO and de-initialization is manged by HAL_UART_DeInit()----> HAL_UART_MspDeInit(). This is HAL convention and best practice and can be ignored by developers.
* Some STM32 MCU need clock source configuration also.

### HAL polling mode
* For polling Mode, HAL_UART_Transmit()  and HAL_UART_Receive() are API to manage data transfer. These API support timeout and timeout will only work if HAL_IncTick() is called every 1ms from SysTick timer ISR.

### HAL interrupt mode
* For interrupt mode, enable USARTx_IRQn interrupt and implement corresponding USARTx_IRQHandler()-
```
HAL_NVIC_SetPriority(USART2_IRQn, 0, 0);
HAL_NVIC_EnableIRQ(USART2_IRQn);
```
* Call HAL_UART_IRQHandler() inside the USARTx_IRQHandler() to manage interrupt activities automatically(HAL way!!).  
* Use HAL_UART_Transmit_IT() to exchange data in interrupt way and good way is to write code like this to make sure that transmission is successful before sending another data-
```
while(large buffer) {
  buffer_portion = pick a portion from large buffer
  HAL_UART_Transmit_IT(..., buffer_portion) 
  while( (HAL_UART_GetState(&huartHdle) == HAL_UART_STATE_BUSY_TX) || (HAL_UART_GetState(&huartHdle) == HAL_UART_STATE_BUSY_TX_RX) );
}
```
* HAL_UART_TxCpltCallback() ic cbk for tx completion
* For data transmission, keep an eye on Data Register Empty(TXE) and for data reception, consider RXNE is not asserted true.
* HAL_UART_Receive_IT()  is used to receive data in interrupt mode. HAL_UART_RxCpltCallback() called by HAL to notify data is received
* HAL_UART_ErrorCallback() is used by HAL specifically HAL_UART_IRQHandler() to report error
```
void HAL_UART_ErrorCallback(UART_HandleTypeDef *huart) {
     if(huart->ErrorCode == HAL_UART_ERROR_ORE) {
          HAL_UART_Receive_IT(huart, readBuf, 1);
      }
}

Error codes are defined below-

HAL_UART_ERROR_NONE       No error occurred
HAL_UART_ERROR_PE         Parity check error
HAL_UART_ERROR_NE         Noise error
HAL_UART_ERROR_FE         Framing error
HAL_UART_ERROR_ORE        Overrun error
HAL_UART_ERROR_DMA        DMA Transfer error
```

# I2C
* Two lines are needed for communication. One for clock and one for data(half duplex and in open drain)-
1. SDA - Serial data line 
2. SCL - Serial clock line
* invented by Philips
* Master, slave concept. Master should know the address to communicate with slave
* Address may be 7 bit or 10 bit
* SDA and SCL should be  pulled up by using registers(usually 4.7KΩ but register value must be calculated). without it no communication will happen between master and slave. In STM32 MCU , usually developer use internal pull up register(have usually 20KΩ value) and then can sometime take more time to reach at HIGH state so suggested way is to use external registers.
* Master only generate the clock. On some MCU there are no dedicated master slave but roles can be dynamically change and on some MCU some peripherals will always be slave(like sensors)
* multi master setup is possible. if 2 master communicate with same slave then data inconsistency problem may occur(because bus is common). If two controllers wish to take ownership of the bus at one time, whichever device pulls SDA low first wins the race and gains control of the bus. 
* Master always generate start and stop condition towards slaves and they can only generate start/stop signal when line is free.
* On startup, every slave is in alert mode. Its programmer responsibility to connect with specific slave. With one master slave connectivity will be 1 by one.
* Data (8 bit frame)must be stable when SCL is high and transition can only happen when SCL is low.

## communication
* In UART, start is always 1 bit low and stop is 1 bit high(with or without parity)
* In i2c, start condition is - 
```

       1___|___        |
SDA        |    \      |
       0   |     \_____|_
           |           |
       1___|___________|___
SCL        |   Start   |
       0
```
* In i2c, stop condition is - 
```

       1   |      _____|
SDA        |     /     |
       0___|____/      |_
           |           |
       1___|___________|___
SCL        |   Stop    |
       0
```
* How communication happens -
1. [START CONDITION] Initially controller will send start condition(SCL high and SDA high to low)
2. [ADDRESS FRAME] then controller will send 7 or 10 bit slave address
3. [ADDRESS FRAME] then controller will send receiving issue Read(1) or Write(0) command 
4. [ACK/NACK FRAMES] After this receiving slave will take control and 
>  send  ACK by pulling SDA line to LOW. 
> for ACK/NACK, master release the the sda and because of pull up register sda line will go to high but then slave can pull it down because of open-drain configuration
> ACK will be sent after every byte of data transfer
> If no slave is responding then SDA line will be HIGH(1) and exchange will be halted. This is NACK case. 
5. [DATA FRAMES] Clock pulses will be continuously by controller and either controller or slave will send data based on R/W bit
6. [STOP CONDITION] Controller will send stop condition(SCL high and SDA low to high)

# Clock Stretching
* Slave device will pull scl line low to halt the data transmission(because they are processing data etc and they need more time to send data)
* This is optional feature  and may not be available with every slave device

## Frames
*Basic  I2C message structure
```
 _____________________________________________________________________
|       |               |        |        |         |       |         |
| Start | Slave address |  R/W   |  ACK   |   Data  |   Ack |    Stop |
|_______|_______________|________|________|_________|_______|_________|

```

### Data Validation
* TBD

## Data Speed Mode
1. Normal Mode at 100KHz
2. Fast Mode at 400KHz
3. Fast-mode plus, at 1MHz
4. High-speed mode, at 3.4MHz
5. Ultra-fast mode, at 5MHz


# Readings
* Flashing board from command line - https://kleinembedded.com/stm32-without-cubeide-part-1-the-bare-necessities/
* Linker script - https://medium.com/@mkklyci/an-introduction-to-linker-files-crafting-your-own-for-embedded-projects-60ad17193229



