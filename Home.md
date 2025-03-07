Planned functionality:

1) Master Card (ID configurable via Web Admin GUI)
2) Access Log (Local file buffer using `millis()` timestamp and sent to server)
3) Web UI redirecting to remote access log.

Web Admin - Configurable settings

1) AP SSID
2) Wifi SSID
3) Master Card ID
4) Switch sides (Door 1 vs 2)
4) Test mode (local file buffer)
5) Remote log endpoint (POST URL, API key)

QR CODE: -> PDF with instructions
## Basic Usage

#### When Controller is Reset: `MASTER MODE`

- First card tapped is Master Card (short beep)
- Any additional cards are given entry access (short beep)
- Tap Master Card to exit (3 minute timeout)
- Buzzer 3 SHORT beep + SLAVE LED OFF

#### When Master Card is tapped 1 time: `ADD MODE`

- Buzzer 1 LONG beep + SLAVE LED ON
- Any additional card tapped is given entry access (short beep)
- Tap Master Card to exit (3 minute timeout)
- Buzzer 3 SHORT beep + SLAVE LED OFF

#### When Master Card is tapped 2 times: `DELETE MODE`

- Buzzer 2 LONG beep + SLAVE LED ON
- Any additional card tapped is removed entry access (2x short beep)
- Tap Master Card to exit (3 minute timeout)
- Buzzer 3 SHORT beeps + SLAVE LED OFF

#### When Master Card is tapped 3 times: `RESET MODE`

- Buzzer 3 LONG beep + SLAVE LED ON
- All cards are removed
- Any additional card tapped is given entry access (short beep)
- Tap Master Card to exit (3 minute timeout)
- Buzzer 3 SHORT beep + SLAVE LED OFF

#### Please note

- Admin UI (AP Mode - SSID+password) is available during any of above modes

## Logging

- Local log file (TF card) accumulates entries with `millis()` timestamp
- Every 15 minutes (configurable) a HTTP PUT request is made 
- Log file rotates after 10K lines or when restarting (max ~500KB)
- 10 log files. SD Card support?. No limit to log files (reset device deletes the logs)

```
0T00:00:01, ----- BOOTING -------
0T00:00:05, 29587925 NEW MASTER KEY CARD
0T00:00:15, ADD MODE - ENTER
0T00:00:21, 12345678 ADDED
0T00:00:29, 13636703 ADDED
0T00:01:20, ADD MODE - EXIT
0T00:05:45, 16365679 DENIED
0T00:06:06, 12345678 GRANTED
0T00:06:17, 13636703 GRANTED
1T00:06:35, 12345678 GRANTED
1T00:15:15, REMOVE MODE - ENTER
2T00:15:23, 12345678 REMOVED
2T00:15:34, REMOVE MODE - EXIT
2T00:06:06, 12345678 DENIED
0T00:00:01, ----- BOOTING -------
0T00:01:45: 16365679 DENIED
0T00:02:06: 12345678 DENIED
0T00:03:17: 13636703 GRANTED
0T00:04:01, ----- FACTORY RESET -------
0T00:00:05, 29587925 NEW MASTER KEY CARD
0T00:05:45, 16365679 DENIED
```

Log types

- Access Granted (time, card nick, door #)
- Access Denied (time, card nick, door #)
- Restart
- Master Mode enter (ADD / REMOVE / RESET)
- Master Mode ADD / REMOVE single card
- Master Mode exit

