Planned functionality:

1) Master Card (ID configurable via Web GUI)
2) Access Log (Timestamps are tricky!) 

When Master Card is tapped 1 time: ADD MODE

- Buzzer 1 LONG beep + SLAVE LED ON
- Any additional card tapped is given entry access
- Tap Master Card to exit (30s timeout)
- Buzzer 3 SHORT beep + SLAVE LED OFF

When Master Card is tapped 2 times: DELETE MODE

- Buzzer 2 LONG beep + SLAVE LED ON
- Any additional card tapped is removed entry access
- Tap Master Card to exit (30s timeout)
- Buzzer 3 SHORT beeps + SLAVE LED OFF

When Master Card is tapped 3 times: RESET MODE

- Buzzer 3 LONG beep + SLAVE LED ON
- All cards are removed
- Any additional card tapped is given entry access
- Tap Master Card to exit (30s timeout)
- Buzzer 3 SHORT beep + SLAVE LED OFF
