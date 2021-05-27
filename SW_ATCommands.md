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
| duration | 10..15300000 | milliseconds |

Play dial tone:

    AT-STTONE=1,1,15300000

Stop playing:

    AT-STTONE=0


### AT+SIMTONE - Play user defined tones
    AT+SIMTONE=<mode>,<frequency>,<periodOn>,<periodOff>[,<duration>] 

| Parameter| Values | Description
| ------ | ------ | ------ |
| mode | 0,1 | 1=play, 0=stop playing |
| frequency | 20..20000 | Hz |
| periodOn | 200..25500 | milliseconds, must be multiple of 100 |
| periodOff | 0..25500 | milliseconds, must be multiple of 100 |
| duration | 10..500000 | milliseconds |

Play a 425Hz tone for 500ms, pause for 500ms, repeat for 5 minutes (this is almost a german "busy" tone, which should be actually 480ms but good enough since we can only play multiples of 100):
    
    AT+SIMTONE=1,425,500,500,300000

Stop playing:

    AT+SIMTONE=0

### AT+CALS - Ringtone
    AT+CALS=<n>[,<switch>] 
| Parameter| Values | Description
| ------ | ------ | ------ |
| n | 0,19 | Ringtone # |
| switch | 0,1 | 1=play, 0=stop playing |

Play ringtone #4:

    AT+CALS=4,1

Stop playing:

    AT+CALS=4,0

### Battery status
    
    AT+VTS

Response: [0=not charging,1=charging,2=charging finished],0..100%,Voltage in mV

# Typical responses
| Response | Description |
| -------- | ------------ |
| OK | Acknowledges execution of a Command |
| CONNECT | A connection has been established; the DCE is moving from Command state to online data state |
| RING | The DCE has detected an incoming call signal from network  |
| NO CARRIER | The connection has been terminated or the attempt to establish a connection failed |
| ERROR | Command not recognized, Command line maximum length exceeded, parameter value invalid, or other problem with processing the Command line |
| NO DIALTONE | No dial tone detected  |
| BUSY | Engaged (busy) signal detected  |
| NO ANSWER | "@" (Wait for Quiet Answer) dial modifier was used, but remote ringing followed by five seconds of silence was not detected before expiration of the connection timer (S7)  |
| PROCEEDING | An AT command is being processed |