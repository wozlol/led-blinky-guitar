# LED Blinky Guitar

![LED Blinky Guitar](photo.jpg)

Twelve LEDs in a Squier II electric guitar, triggered by a magnetometer that detects movement like a compass, so the sparkle matches the player's moves. Uses every pin on the Pro Micro.

Notes: some LEDs were wired with positive as the common and four bi-color LEDs are common-negative, so on and off are reversed for those four. The Pro Micro only has 100 mA to give, 20 mA per pin, so only one LED lights at a time.

## Hardware

SparkFun Pro Micro or Arduino Leonardo.

## Code

- [`LEDBlinkyGuitar/LEDBlinkyGuitar.ino`](LEDBlinkyGuitar/LEDBlinkyGuitar.ino)

## Write-Up

Photos, video and the full story are on [woz.lol](https://woz.lol/led-blinky-guitar/).

## License

MIT, see [LICENSE](LICENSE).
