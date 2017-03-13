# sim800 AT Commands

Here is an overview of all relevant commands for this project. You can find the full documentation [here](http://simcom.ee/documents/SIM800/SIM800%20Series_AT%20Command%20Manual_V1.09.pdf)

## Call related
### ATD - Dial a number
    ATD<Number>;
### ATA - Answer an incoming call
    ATA
### ATH - Hang up, end call
    ATH


## Configuration
### AT+CMIC - Microphone gain setting
    AT+CMIC=<channel>,<gainlevel>
| Parameter| Values | Description
| ------ | ------ | ------ |
| channel | 0..3 | Main audio channel is 0, so just use 0 and don't care |
| gainlevel | 0..15 | 0db to 22.5 db |

Maximum gain:

    AT+CMIC=0,15

### AT+CRSL - Ringer sound level
    AT+CRSL=<level>
| Parameter| Values | Description
| ------ | ------ | ------ |
| level | 0..100 | volume level |

Turn ringer off:

    AT+CRSL=0

## Tone generation
### AT+STTONE - Play predefined tones
    AT+STTONE=<mode>,<tone>,<duration> 
| Parameter| Values | Description
| ------ | ------ | ------ |
| mode | 0,1 | 1=play, 0=stop playing |
| tone | 1..8, 16..20 |1 Dial Tone, 2 Called Subscriber Busy, 3 Congestion, 4 Radio Path Acknowledge, 5 Radio Path Not  available / Call Dropped, 6 Error / Special information, 7 Call Waiting Tone, 8 Ringing Tone, 16 General Beep, 17 Positive Acknowledgement Tone, 18 Negative Acknowledgement or Error Tone, 19 Indian Dial Tone, 20 American Dial Tone |
| duration | 10..15300000 | duration in ms |

Play dial tone:

    AT-STTONE=1,1,15300000

Stop playing:

    AT-STTONE=0


### AT+SIMTONE - Play user defined tones
    AT+SIMTONE=<mode>,<frequency>,<periodOn>,<periodOff>[,<duration>] 
### AT+CALS - Ringtone
