# Horologium

Sun, Moon and calendar in one simple Android app. Works fully offline.

<a href="https://play.google.com/store/apps/details?id=sim.horologium.app"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="80"></a>

![Horologium](app/src/main/ic_launcher-playstore-feature.png)

**No ads. No account. No internet connection needed.** That makes it handy for hiking, travel,
photography and anywhere without signal.

## Features

- **Sun:** sunrise, sunset and day length for any place on Earth. Enter the coordinates yourself or
  fill them in once from GPS. Daylight saving time rules for the EU and US/Canada are supported.
- **Moon:** current phase, illumination, age, distance and constellation, plus the dates of the next
  full and new Moon.
- **Calendar:** month view with ISO week numbers, the day of the year and the days left in the year.
- **Compass and barometer:** azimuth and air pressure, on devices that have these sensors.
- **Zodiac:** signs with their date ranges, today's sign highlighted, and the Chinese zodiac years.

The layout adapts to phones and tablets in portrait and landscape, and has light and dark themes.
The app is available in 24 languages.

## Permissions

Location is the only permission Horologium asks for. It is used to fill in your coordinates from GPS,
and you can type them in by hand instead.

## Requirements

Android 9 or newer.

## Building

Open the project in a version of Android Studio that supports Android Gradle Plugin 9.5, with
Android SDK 36 installed, or build from the command line:

```
sh gradlew assembleDebug
```

## License

[GNU General Public License v3.0](LICENSE)
