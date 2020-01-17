This is what api.log and serial.log look like when the desktop app issues a “home” command.

```
api.log
2019-07-24 19:16:31,066 opentrons.drivers.smoothie_drivers.driver_3_0 INFO [Line 1370] Home before update pos {'A': 218.0, 'Z': 218.0, 'X': 418, 'Y': 350.0}
2019-07-24 19:16:31,099 opentrons.drivers.smoothie_drivers.driver_3_0 INFO [Line 1383] Homed position after {'Y': 350.0}
2019-07-24 19:16:34,349 opentrons.drivers.smoothie_drivers.driver_3_0 INFO [Line 1370] Home before update pos {'B': 18.0}
2019-07-24 19:16:34,382 opentrons.drivers.smoothie_drivers.driver_3_0 INFO [Line 1383] Homed position after {'B': 18.0}
2019-07-24 19:16:37,608 opentrons.drivers.smoothie_drivers.driver_3_0 INFO [Line 1370] Home before update pos {'C': 18.0}
2019-07-24 19:16:37,640 opentrons.drivers.smoothie_drivers.driver_3_0 INFO [Line 1383] Homed position after {'C': 18.0}


serial.log
019-07-24 19:16:25,422 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.8 B0.05 C0.05 X0.3 Y0.3 Z0.8 G4P0.005 G28.2AZ\r\n\r\n'
2019-07-24 19:16:27,203 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.8 B0.05 C0.05 X0.3 Y0.3 Z0.8 G4P0.005 G28.2AZ\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:27,206 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:27,211 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:27,214 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\n'
2019-07-24 19:16:27,252 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:27,255 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:27,260 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:27,262 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M203.1 Y50\r\n\r\n'
2019-07-24 19:16:27,269 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M203.1 Y50\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:27,271 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:27,276 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:27,279 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.05 X0.3 Y0.8 Z0.1 G4P0.005 G91 G0Y-28 G0Y10 G90\r\n\r\n'
2019-07-24 19:16:27,320 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.05 X0.3 Y0.8 Z0.1 G4P0.005 G91 G0Y-28 G0Y10 G90\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:27,322 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:28,138 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:28,140 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M203.1 X80\r\n\r\n'
2019-07-24 19:16:28,147 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M203.1 X80\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:28,149 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:28,154 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:28,158 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.05 X1.25 Y0.3 Z0.1 G4P0.005 G28.2X\r\n\r\n'
2019-07-24 19:16:29,362 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.05 X1.25 Y0.3 Z0.1 G4P0.005 G28.2X\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,364 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:29,370 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,372 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M203.1 A125 B50 C50 X600 Y400 Z125\r\n\r\n'
2019-07-24 19:16:29,382 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M203.1 A125 B50 C50 X600 Y400 Z125\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,384 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:29,390 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\ro\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,392 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\n'
2019-07-24 19:16:29,431 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,433 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:29,439 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\ro\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,441 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M203.1 Y80\r\n\r\n'
2019-07-24 19:16:29,448 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M203.1 Y80\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:29,450 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:29,455 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,458 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.05 X0.3 Y1.25 Z0.1 G4P0.005 G28.2Y\r\n\r\n'
2019-07-24 19:16:29,784 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.05 X0.3 Y1.25 Z0.1 G4P0.005 G28.2Y\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,787 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:29,792 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:29,794 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M203.1 Y8\r\n\r\n'
2019-07-24 19:16:29,800 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M203.1 Y8\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:29,802 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:29,808 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\ro\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,810 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'G91 G0Y-3 G90\r\n\r\n'
2019-07-24 19:16:29,817 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'G91 G0Y-3 G90\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,819 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:30,204 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:30,206 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'G28.2Y\r\n\r\n'
2019-07-24 19:16:30,562 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'G28.2Y\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:30,565 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:30,600 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:30,603 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'G91 G0Y-3 G90\r\n\r\n'
2019-07-24 19:16:30,609 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'G91 G0Y-3 G90\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:30,611 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:30,995 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:30,998 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M203.1 A125 B50 C50 X600 Y400 Z125\r\n\r\n'
2019-07-24 19:16:31,008 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M203.1 A125 B50 C50 X600 Y400 Z125\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:31,010 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:31,015 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\ro\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:31,018 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\n'
2019-07-24 19:16:31,057 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:31,059 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:31,064 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:31,071 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M114.2\r\n\r\n'
2019-07-24 19:16:31,089 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M114.2\r\n\r\nok MCS: X:418.0000 Y:350.0000 Z:218.0000 A:218.0000 B:18.0000 C:18.0000\r\nok
\r\nok\r\n'
2019-07-24 19:16:31,091 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:31,097 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:31,127 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.5 C0.05 X0.3 Y0.3 Z0.1 G4P0.005 G28.2B\r\n\r\n'
2019-07-24 19:16:34,290 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.5 C0.05 X0.3 Y0.3 Z0.1 G4P0.005 G28.2B\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:34,292 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:34,298 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\n\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:34,300 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\n'
2019-07-24 19:16:34,340 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:34,342 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:34,348 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\ro\n\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:34,354 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M114.2\r\n\r\n'
2019-07-24 19:16:34,372 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M114.2\r\n\r\nok MCS: X:418.0000 Y:350.0000 Z:218.0000 A:218.0000 B:18.0000 C:18.0000\r\nok
\r\nok\r\n'
2019-07-24 19:16:34,374 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:34,380 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\ro\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:34,389 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.5 X0.3 Y0.3 Z0.1 G4P0.005 G28.2C\r\n\r\n'
2019-07-24 19:16:37,550 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.5 X0.3 Y0.3 Z0.1 G4P0.005 G28.2C\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:37,552 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:37,558 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\ro\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:37,560 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\n'
2019-07-24 19:16:37,599 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:37,601 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:37,607 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:37,612 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M114.2\r\n\r\n'
2019-07-24 19:16:37,630 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M114.2\r\n\r\nok MCS: X:418.0000 Y:350.0000 Z:218.0000 A:218.0000 B:18.0000 C:18.0000\r\nok
\r\nok\r\n'
2019-07-24 19:16:37,633 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:37,638 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\n\no\r\nk\r\nok\r\nok\r\n'
```


This is what api.log and serial.log look like when the desktop app issues a “jog 1mm up” command.

```
api.log
2019-07-24 20:10:00,963 opentrons.deck_calibration.endpoints INFO [Line 608] Dispatching {'command': 'jog', 'axis': 'z', 'direction': 1, 'step': 1, 'token': 'b8d6f67e-ae4e-11e9-95bc-0242aadb
f1da'}

serial.log
2019-07-24 20:10:00,971 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.8 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005 G0A32.7\r\n\r\n'
2019-07-24 20:10:01,011 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.8 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005 G0A32.7\r\n\r\nok\r\nok\r\n'
2019-07-24 20:10:01,013 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 20:10:01,068 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\r\nok\r\nok\r\n'
```