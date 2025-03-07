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

## Logging

- Local log file (TF card) accumulates entries with `millis()` timestamp
- Every 15 minutes (configurable) a HTTP PUT request is made 
- Log file rotates after 10K lines or when restarting (max ~500KB)
- 10 log files. SD Card support?. No limit to log files (reset device deletes the logs)


Log types

- Access Granted (time, card nick, door #)
- Access Denied (time, card nick, door #)
- Restart
- Master Mode enter (ADD / REMOVE / RESET)
- Master Mode ADD / REMOVE single card
- Master Mode exit

## Basic Usage

When Controller is Reset: MASTER MODE

- First card tapped is Master Card
- Admin UI (AP Mode - SSID+password)
- Fill in Wifi SSID+Password 
- If no wifi/ntp: use LOCAL mode timestamps
- Fill in telemetry 

When Master Card is tapped 1 time: ADD MODE

- Buzzer 1 LONG beep + SLAVE LED ON
- Any additional card tapped is given entry access (short beep)
- Tap Master Card to exit (30s timeout)
- Buzzer 3 SHORT beep + SLAVE LED OFF

When Master Card is tapped 2 times: DELETE MODE

- Buzzer 2 LONG beep + SLAVE LED ON
- Any additional card tapped is removed entry access (2x short beep)
- Tap Master Card to exit (30s timeout)
- Buzzer 3 SHORT beeps + SLAVE LED OFF

When Master Card is tapped 3 times: RESET MODE

- Buzzer 3 LONG beep + SLAVE LED ON
- All cards are removed
- Any additional card tapped is given entry access (short beep)
- Tap Master Card to exit (30s timeout)
- Buzzer 3 SHORT beep + SLAVE LED OFF
