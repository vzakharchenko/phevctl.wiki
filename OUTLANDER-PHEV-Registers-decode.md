# Register 01
01 01 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 01    |      BATT_HEAT_TYPE       |        BATT_HEAT_TYPE_B       |        BATT_HEAT_TYPE_A = 0; BATT_HEAT_TYPE_B = 1;  BATT_HEAT_TYPE_NOT_PRESENT = 2; BATT_HEAT_TYPE_SNA = 3;         |
| 2   | 01    |       OPTION_HTR_PRSNT (HEATER PRESENT)      |       PRESENT        |       1 - PRESENT;  0- NOT         |

# Register 02
02 00 00 00 
| byte | value | description | current value | posible values |
|------|-------|-------------|---------------|----------------|
| 1    | 02    |       ?      |         ?      |       ?         |
| 2    | 00    |       ?     |         ?      |       ?         |
| 3    | 00    |       KO_WF_CHG_GUN_STATUS_EVR (Battery Warning status)      |        none       |      none=0 topbattwarminginfo_plugin_1 =1, topbattwarminginfo_plugin_2=2,  topbattwarminginfo_warm_1=3,   topbattwarminginfo_warm_2=4,  topbattwarminginfo_stop_1=5,  topbattwarminginfo_stop_2=6,  topbattwarminginfo=7      |
| 4    | 00    |     ?        |       ?        |      ?          |

| KO_WF_CHG_GUN_STATUS_EVR  |   |
|---|---|
| topbattwarminginfo_plugin_1  | The vehicle can't run due to a low drive battery temperature. The drive battery is now warming up, please wait.  |
| topbattwarminginfo_plugin_2  | The vehicle can't run due to a low drive battery temperature. Heating the drive battery is required in order to run, but conditions for heating have not been met. Heating of the drive battery will start when the outside temperature rises and the vehicle is plugged-in, please wait.  |
| topbattwarminginfo_warm_1  |  The vehicle can now run because the temperature of the drive battery rose |
| topbattwarminginfo_warm_2  | The vehicle can't run due to a low drive battery temperature. The drive battery is now warming up, please wait.  |
|  topbattwarminginfo_stop_1 | There is a possibility that the low temperature of the drive battery is causing it not to run. To heat the drive battery, please put the vehicle in the READY state or plug-in the charger.  |
|  topbattwarminginfo_stop_2 |  The vehicle can\'t run due to a low drive battery temperature. Heating the drive battery is required in order to run, but conditions for heating have not been met. Heating of the drive battery will start when the outside temperature rises and the vehicle is plugged in, please wait. |
|  topbattwarminginfo |  Please insert the charge cable to prevent low drive battery temp. Warm-up will start upon insertion. |

  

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
# Register 07
01 
# Register 0B
01 
# Register 0C
01 
# Register 0D
01 
# Register 0F
00 
# Register 10
00 00 00 
# Register 11
00 
# Register 12
15 03 12 0A 18 23 04 
# Register 13
00 
# Register 14
00 00 00 00 00 00 00 
# Register 15
03 4A 41 34 4A 32 34 41 35 58 4B 5A 36 30 37 37 31 32 00 01 
# Register 16
02 41 06 42 06 03 FE 00 
# Register 17
01 
# Register 18
00 00 00 00 
# Register 1A
00 00 00 00 00 