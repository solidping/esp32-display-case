# ESP32-S3 display case

A 3D-printable desk case, without screws, for the ES3C28P board: ESP32-S3 with a 2.8" touch screen, also sold as the
Freenove FNK0104B. It suits the [SolidPing display](https://github.com/solidping/esp32-display).

![The case from several angles](preview.png)

## Files

| Version | File | Changes |
|---|---|---|
| 1.1.0 | [esp32-s3-display-case-v1.1.0.3mf](esp32-s3-display-case-v1.1.0.3mf), or [the front only](esp32-s3-display-case-v1.1.0-front-only.3mf) | The window is centred on the lit area of the screen and hides the black band next to it. The rear shell is the same as in 1.0.0: to upgrade, print the front only. |
| 1.0.0 | [esp32-s3-display-case-v1.0.0.3mf](esp32-s3-display-case-v1.0.0.3mf) | First version |

Status: 1.0.0 has been printed and assembled. 1.1.0 is checked on the 3D model only and has not been printed yet.

## Print

The file is a Bambu Studio project for the A1 mini: PLA, 0.4 mm nozzle, 0.2 mm layers, supports on. The parts are
already oriented. Keep the case away from hot places such as a car in the sun: PLA softens at around 55 to 60 °C.

## Assemble

1. Lay the board on the 4 pins of the front part, screen down, with its USB-C port towards the opening.
2. The battery and its switch are optional: the switch fits in the frame next to the USB-C opening.
3. Press the rear shell straight on until the 4 clips snap.

To open it, push the clips in through the small windows on the sides.

The board sits upside down compared to the original case: the firmware must rotate the display and the touch by 180°.

## Credits and licence

This is a remix of "2.8inch LCD ESP32-S3 Display Desk Case" by **sdvn**, published on MakerWorld (user id 942643628)
under CC BY-NC-SA. Changes from the original:

- The USB-C opening and the battery switch are on the other side: on the right, seen from the front.
- 4 pins hold the board, in place of the screws and the threaded inserts. The screw holes are closed.
- 4 clips hold the front.
- The window is smaller, bevelled, and centred on the lit area of the screen.
- The project uses a PLA profile.

This remix keeps the licence of the original: [CC BY-NC-SA 4.0](LICENSE). Credit sdvn and this remix, do not use it
commercially, and share what you make from it under the same licence. sdvn does not endorse this remix.
