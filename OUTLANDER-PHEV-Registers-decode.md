# Register 01
01 01 
| byte | value | description | current value | posible values | Описание |
|------|-------|-------------|---------------|----------------|---------|
| 1    | 01    |      BATT_HEAT_TYPE       |        BATT_HEAT_TYPE_B       |        BATT_HEAT_TYPE_A = 0; BATT_HEAT_TYPE_B = 1; BATT_HEAT_TYPE_NOT_PRESENT = 2; BATT_HEAT_TYPE_SNA = 3;         | Тип подогрева батареи | 
| 2   | 01    |       OPTION_HTR_PRSNT (HEATER PRESENT)      |       PRESENT        |       1 - PRESENT;  0- NOT         | Устанвлен ли отопитель для климат контроля |

# Register 02
02 00 00 00 
| byte | value | description | current value | posible values | Описание |
|------|-------|-------------|---------------|----------------|---------|
| 1    | 02    |       ?      |         ?      |       ?         | |
| 2    | 00    |       ?     |         ?      |       ?         | |
| 3    | 00    |       KO_WF_CHG_GUN_STATUS_EVR (Battery Warning status)      |        none       |      none=0 topbattwarminginfo_plugin_1 =1, topbattwarminginfo_plugin_2=2,  topbattwarminginfo_warm_1=3,   topbattwarminginfo_warm_2=4,  topbattwarminginfo_stop_1=5,  topbattwarminginfo_stop_2=6,  topbattwarminginfo=7      | Педупреждение о состоянии батареи |
| 4    | 00    |     ?        |       ?        |      ?          | |

| KO_WF_CHG_GUN_STATUS_EVR  |   |   |
|---|---|---|
| topbattwarminginfo_plugin_1  | The vehicle can't run due to a low drive battery temperature. The drive battery is now warming up, please wait.  | Невозможно движение автомобиля из-за низкой температуры тяговой батареи. Для прогрева батареи включите режим READY или подключите зарядку.|
| topbattwarminginfo_plugin_2  | The vehicle can't run due to a low drive battery temperature. Heating the drive battery is required in order to run, but conditions for heating have not been met. Heating of the drive battery will start when the outside temperature rises and the vehicle is plugged-in, please wait.  |  Невозможно движение автомобиля из-за низкой температуры тяговой батареи. Подключите зарядку для прогрева батареи.|
| topbattwarminginfo_warm_1  |  The vehicle can now run because the temperature of the drive battery rose |  Температура тяговой батареи повысилась, автомобиль может начать движение. |
| topbattwarminginfo_warm_2  | The vehicle can't run due to a low drive battery temperature. The drive battery is now warming up, please wait.  | Автомобиль не может эксплуатироваться из-за низкой температуры тяговой батареи. Батарея подогревается. Пожалуйста, подождите! |
|  topbattwarminginfo_stop_1 | There is a possibility that the low temperature of the drive battery is causing it not to run. To heat the drive battery, please put the vehicle in the READY state or plug-in the charger.  | Автомобиль не может эксплуатироваться из-за низкой температуры тяговой батареи. Требуется подогреть батарею, но не обеспечены необходимые условия для подогрева. Пожалуйста, подождите, пока повысится внешняя температура. |
|  topbattwarminginfo_stop_2 |  The vehicle can\'t run due to a low drive battery temperature. Heating the drive battery is required in order to run, but conditions for heating have not been met. Heating of the drive battery will start when the outside temperature rises and the vehicle is plugged in, please wait. | Автомобиль не может эксплуатироваться из-за низкой температуры тяговой батареи. Необходимо подогреть батарею, но не обеспечены необходимые условия для подогрева. Нагрев батареи начнется, как только внешняя температура повысится и автомобиль будет подключен к зарядному устройству. Пожалуйста, подождите! |
|  topbattwarminginfo |  Please insert the charge cable to prevent low drive battery temp. Warm-up will start upon insertion. | Пожалуйста, подключите зарядку тяговой батареи для предотвращения понижения температуры. Прогрев батареи начнется после подключения зарядки. |

  
# Register 03
01 75 77 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 01    |      ?       |          ?     |     ?           |
| 2    | 75    |       ?      |        ?       |       ?         |
| 3    | 77    |        ?     |      ?         |         ?       |

# Register 04
00 FF FF 03 00 FF FF 03 00 FF FF 03 00 FF FF 03 00 FF FF 03 
# Register 05
01 00 FE 07 00 FE 07 00 FE 07 00 FE 07 00 FE 07 
# Register 06
00 4A 41 34 4A 32 34 41 35 58 4B 5A 36 30 37 37 31 32 00 01 
- VIN code: JA4J24A5XKZ607712
# Register 07
01 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 01    |      ?      |         ?      |       ?         |
# Register 0B
01 
| byte | value | description | current value | posible values | Описание |
|------|-------|-------------|---------------|----------------|---------|
| 1    | 01    |     Pre air conditioning control       |        cannot be controlled      |       00- can be controlled / 01 -cannot be controlled      |        Возможно ли работать удаленно с климат контролем      |
# Register 0C
01 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 01    |      ?      |         ?      |       ?         |
# Register 0D
01 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 01    |      ?      |         ?      |       ?         |

# Register 0F
00 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 00    |      CHG_ERROR_STAT       |          ?     |  ?           |
# Register 10
00 00 00 
| byte | value | description | current value | posible values | Описание |
|------|-------|-------------|---------------|----------------|---------|
| 1    | 00    |      Pre A/C has stopped (PRE_AC_STAT)       |          none     |     none=0, errACinfo=3           | Предупреждение об остановке климат контроля |
| 2    | 00    |       ?      |        ?       |       ?         | |
| 3    | 00    |        ?     |      ?         |         ?       | |

| PRE_AC_STAT  |   | |
|---|---|--|
| errACinfo  | Pre A/C has stopped. Possible causes of this are as follows: Door is Open. Main battery level is Low. Drive Battery temperature is Low. | Уведомление: предустановленный таймер климат-контроля остановлен. Возможные причины этого заключаются в следующем: Дверь открыта. Низкий уровень заряда тяговой батареи. |

# Register 11
00 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 00    |      AC_ERROR_STAT       |          ?     |     ?           |

# Register 12
15 03 12 0A 18 23 04 
- current date

| byte | value | description | current value | possible values |
|------|-------|-------------|---------------|----------------|
| 1    | 15    |      year       |          21     |     1 to 99           |
| 2    | 03    |      month       |          03 (march)    |     1 to 12           |
| 3    | 12    |      day       |          18   |     1-31           |
| 4    | 0A    |      hour       |          10   |     0-23           |
| 5    | 18    |      minutes       |          24   |     0-59           |
| 6    | 23    |      seconds       |          35   |     0-59           |
| 7    | 4    |      day of week       |          Thursday(4)   |     1-7           |

# Register 13
00 

| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 00    |      BUP_ERROR_STAT       |          ?     |     ?           |
# Register 14
00 00 00 00 00 00 00 
- Theft Alarm  

| byte | value | description | current value | posible values | Описание |
|------|-------|-------------|---------------|----------------|---------|
| 1    | 00    |   year of alarm      |          none     |     1-99           | Год |
| 2    | 00    |      month  of alarm      |          none    |     1-12           | месяц |
| 3    | 00    |      day  of alarm      |          none   |     1-31           | день |
| 4    | 00    |      hour of alarm       |          none   |     0-23           | час |
| 5    | 00    |      minutes   of alarm     |          none   |     0-59           | минуты |
| 6    | 00    |      seconds   of alarm     |          none   |     0-59           | секунды |
| 7    | 00    |      Theft Alarm Notification     |          none   |     0=none, 1=err1intrusion, 2=err1movement, 3=err1perimeter, 4=err1ignition, 5= err1silent, otherwise= err1other          | Предупреждение противоугонной системы |

| alarm type  |   | |
|---|---|--|
| err1intrusion  | Theft Alarm Notification. Unauthorized Intrusion Occurred. | Зарегистрировано неавторизированное вторжение|
| err1movement  | Theft Alarm Notification. Illegal Vehicle Movement Occurred. | Зарегистрировано движение автомобиля |
| err1perimeter  | Theft Alarm Notification. The door was opened Illegally. | Несанкционированное открытие двери |
| err1ignition  | Theft Alarm Notification. Illegal Vehicle Movement Occurred. | Попытка доступа незарегистрированным ключем |
| err1silent  | Theft Alarm Notification. Unauthorized Vibration Occurred. | Зарегистрирована вибрация автомобиля |
| err1other  | Illegal Access Occurred. | Нелегальный доступ к автомобилю | 
# Register 15
03 4A 41 34 4A 32 34 41 35 58 4B 5A 36 30 37 37 31 32 00 01 
- VIN code: JA4J24A5XKZ607712
# Register 16
02 41 06 42 06 03 FE 00 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 02    |      ?       |          ?     |     ?           |
| 2    | 41    |      ?       |          ?     |     ?           |
| 3    | 06    |      ?       |          ?     |     ?           |
| 4    | 42    |      ?       |          ?     |     ?           |
| 5    | 06    |      ?       |          ?     |     ?           |
| 6    | 03    |      ?       |          ?     |     ?           |
| 7    | FE    |      ?       |          ?     |     ?           |
| 8    | 00    |      ?       |          ?     |     ?           |
# Register 17
01 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 01    |      WF_NAV_PRESENT       |          ?     |     ?           |
# Register 18
00 00 00 00 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 00    |      CHG_SCH_SH       |          ?     |     ?           |
| 2    | 00    |      ?       |          ?     |     ?           |
| 3    | 00    |      ?       |          ?     |     ?           |
| 4    | 00    |      ?       |          ?     |     ?           |
# Register 1A
00 00 01 00 00 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 00    |      IGN_STAT       |          OFF     |     OFF - 0, otherwise -1           |
| 2    | 00    |      MANUAL_AC_ON       |          ?     |     ?           |
| 3    | 01    |      ?       |          ?     |     ?           |
| 4    | 00    |      ?       |          ?     |     ?           |

# Register 1B
11 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 11    |      TM_CHG_MODE_STAT       |          ?     |               |

# Register 1C
02 
| byte | value | description | current value | posible values | Описание |
|------|-------|-------------|---------------|----------------|---------|
| 1    | 02    |      AC_MODE_HOT_STAT(The last AC mode)      |       heating        |      1-cooling, 2-heating, 3-windscreen         | последний режим климат контроля |
# Register 1D
23 00 00 03 
| byte | value | description | current value | posible values | Описание |
|------|-------|-------------|---------------|----------------|---------|
| 1    | 23    |      current battery Level       |          35     |      5-94         | Текущий уровень батареи |
| 2    | 00    |   BATTERY HEATING STATUS(BATT_LVL_WRN_ON)      |          off     |         off - 0, heating- 3      | Включен ли подогрев батареи |
| 3    | 00    |     Parking light is on (SLAMP_ACTV)       |          none     |         01-active, 00- none      | Парковочные огни |
| 4    | 03    |      HL_SW_MODE      |          ?     |         ?      | |


# Register 1E
00 00 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 00    |      OBC_IN_V_TYPE      |          ?     |        ?       |
| 2    | 00    |      CHG_STAT      |          ?     |         ?      |
# Register 1F
00 FF FF 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 00    |      OBCHG_OK_ON      |          ?     |        ?       |
| 2    | FF    |      CHG_TIME_MIN      |          ?     |         ?      |
| 2    | FF    |      ?      |          ?     |         ?      |
# Register 21
00
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 00    |      TM_REG_POINT_STAT      |          ?     |        ?       |
# Register 22
00 00 00 00 00 00 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 00    |      AC_PRE_MD      |          ?     |        ?       |
| 2    | 00    |      ?      |          ?     |        ?       |
| 3    | 00    |      AC_PRE_SH      |          ?     |        ?       |
| 4    | 00    |      ?      |          ?     |        ?       |
| 5    | 00    |      AC_PRE_SM      |          ?     |        ?       |
| 6    | 00    |      ?      |          ?     |        ?       |
# Register 23
00 01 00 02 02 
| byte | value | description | current value | posible values | Описание |
|------|-------|-------------|---------------|----------------|---------|
| 1    | 00    |      PRE_AC_ACT      |          none     |        none - 0, activated-1       | Активен ли климат контроль|
| 2    | 01    |      THEFT Alarm Status (THEFT_ARM_STAT)      |          active     |        0-inactive, 1-active       | Активна ли штатная сигнализация |
| 3    | 00    |      Panic Alarm Status(P_ALARM_STAT)      |          inactive     |        0-inactive, 1-active       | Активена panic alarm|
| 4    | 02    |      Hazard Lamp status(HAZ_LAMP_STAT)      |          off     |         02-off, 01-0n       | активна ли аварийка|
| 5    | 02    |      Salon Lamp(R_LAMP_STAT)      |          off     |         02-off, 01-0n, 03-On        | включен ли салоный свет|
# Register 24
01 00 00 00 00 00 00 00 00 00 
| byte | value | description | current value | posible values | Описание |
|------|-------|-------------|---------------|----------------|---------|
| 1    | 01    |      doors Lock status      |          locked     |        02 -unlocked 01 locked     | Закрыты ли двери|
| 2    | 00    |      ?      |          ?     |        ?       |
| 3    | 00    |      KEY_IN_IGN      |          ?     |        ?       | |
| 4    | 00    |      The driver's door is open (BCM_DRV_AJAR)      |          ?     |        ?       | Открыта ли водительская дверь |
| 5    | 00    |      The passenger door is open (BCM_PSG_AJAR)      |          ?     |        ?       | Открыта ли пассажирская дверь |
| 6    | 00    |      Rear right door open (R_R_AJAR)      |          ?     |        ?       | Открыта ли правая задняя дверь |
| 7    | 00    |      Rear left door open (L_R_AJAR)      |          ?     |        ?       | Открыта ли левая задняя дверь |
| 8    | 00    |      The trunk is open(TLG_AJAR)      |          ?     |        ?       | Открыт ли багажник |
| 9    | 00    |      The hood is open(HOOD_AJAR)      |          ?     |        ?       | Открыт ли капот |
| 10    | 00    |      head lights is actived (LOBEAM_ON)      |          none     |        01-activated, 00 - none       | Включены ли фары |
# Register 25
0E 00 FF 
- 12 Volt Battery Charge Scheduler (Расписание когда включается зарядка 12 вольтовой батареи)

| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 0e    |    Hour  (BATT_SH)      |          14     |        0-23       |
| 2    | 00    |     Minutes (BATT_SM)      |          0     |        00       |
| 3    | FF    |      Charging (BATT_CHG)      |          ?     |        ?       |
# Register 26
00 

| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 00    |      ?      |          ?     |        ?       |

# Register 27
00 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 00    |      ?      |          ?     |        ?       |
# Register 28
52 45 4D 4F 54 45 33 37 70 65 65 65 FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF 
- WiFi SSID name: REMOTE37peee
# Register 29
00 01 00 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 00    |      WCM_S_PRSNT      |          ?     |        ?       |
| 2    | 01    |      LHD_RHD      |          LHD     |        01-LHD , 02-RHD       |
| 2    | 00    |      ?      |          ?     |        ?       |
# Register 2C
00 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 00    |      ECU_COMM      |          ?     |        ?       |

# Register C0
30 30 36 30 30 33 30 30 30 30 10 01 00
- ECU VERSION: 0060030000

