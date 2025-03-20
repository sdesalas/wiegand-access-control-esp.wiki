# Wiegand Nano ATMega328P

Planned functionality:

1) Master Card (ADD)
2) Master Card (DELETE)
3) QR CODE: -> PDF with instructions

## Basic Usage

#### When Controller is Reset: `MASTER MODE`

- SLAVE LED FLASHING
- First card tapped is Master Card ADD (beep)
- Second card tapped is Master Card DELETE (beep)
- Buzzer 3 SHORT beep + SLAVE LED OFF
- No Timeout, will keep waiting

#### When Master Card ADD is tapped 1 time: `ADD MODE`

- Buzzer 1 LONG beep + SLAVE LED FLASHING
- Any additional card tapped is given entry access (short beep)
- Tap Master Card to exit (after 5s, 3 minute timeout)
- Buzzer 3 SHORT beep + SLAVE LED OFF

#### When Master Card DELETE is tapped 1 times: `DELETE MODE`

- Buzzer 2 LONG beep + SLAVE LED FLASHING
- Any additional card tapped is removed entry access (2x short beep)
- Tap Master Card to exit (after 5s, 3 minute timeout)
- Buzzer 3 SHORT beeps + SLAVE LED OFF

#### When Master Card DELETE tapped 2 times: `RESET MODE`

- Buzzer 3 LONG beep + SLAVE LED FLASHING
- All cards are removed
- Any additional card tapped is given entry access (short beep)
- Tap Master Card DELETE to exit (after 5s, 3 minute timeout)
- Buzzer 3 SHORT beep + SLAVE LED OFF


## Notes / Troubleshooting

- Wiegand Reader LEDs should be GREEN if connected properly, RED if not
- Wherever first card is tapped becomes the MASTER Reader (save to EEPROM)
- The other reader(s) cannot be used for MASTER card.

