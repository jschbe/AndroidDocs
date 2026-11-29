# SimpleWeather Privacy Policy

Last updated 28 November 2026.

SimpleWeather provides weather forecasts and Android home-screen widgets. The app has no user accounts, advertising, analytics, or tracking.

## Location and online services

**Current location** is optional. If you grant Android’s approximate location permission, SimpleWeather can obtain a position while you use the app. It stores the last usable coordinates and, when available, a place label on your device. Current Location widgets can refresh weather in the background using the stored coordinates while permission remains granted.

Revoking permission stops new position acquisition and further forecast or reverse-geocoding requests using the stored device position. Requests already in progress may have sent the coordinates and may complete. The last position, matching cached weather, and widget selections stay on your device. Saved places continue to refresh independently of location permission. Current Location can refresh again when you restore permission.

SimpleWeather sends forecast coordinates to Open-Meteo over HTTPS for saved places and Current Location. Place searches send your search text and the app’s language. To display translated names, the app can also send a saved place’s provider ID and the requested language.

Open-Meteo says its free API may collect IP addresses for operations and abuse prevention. Its troubleshooting server logs may contain coordinates and are deleted after 90 days. [Open-Meteo terms and privacy information](https://open-meteo.com/en/terms#privacy)

While location permission is granted, SimpleWeather can pass coordinates and the app’s language to Android Geocoder to label your current position. The geocoding service depends on your device and may make a network request. If Google provides the service on your device, see its privacy policy. [Android Geocoder](https://developer.android.com/reference/android/location/Geocoder) · [Google Privacy Policy](https://policies.google.com/privacy)

## Storage, export, and deletion

SimpleWeather keeps saved places and their order, app settings, widget configurations, the last usable device position, place labels, and cached forecasts on the device. Caches let you view previously downloaded weather offline. Forecasts are refreshed as needed, and old hourly entries are pruned as the cache is used. The last position can remain stored until replaced or the app’s storage is cleared.

You can export or import saved places as JSON through Android’s file picker. An export includes saved place details such as names and coordinates. It excludes the last device position, weather caches, preferences, and widget settings. You choose the file location, which may be an external or cloud storage provider subject to its own policy.

SimpleWeather disables automatic Android app-data backup. Its rules exclude its internal app data from both cloud backup and Android device transfer. Device manufacturers may handle transfer differently. Android manages permission grants and may independently restore system settings such as the app language.

You can delete saved places after removing or reassigning any widgets that use them. Removing or reassigning Current Location widgets stops those widgets’ periodic requests for the stored position. To remove all local app data, including the stored device position and caches, clear SimpleWeather’s storage in Android Settings or uninstall the app. Delete exported files separately from the location or provider where you saved them. Clearing app data or uninstalling does not delete those files or logs held by service providers.

## Privacy contact

For privacy questions or requests, email [android@jochen-schmitt.com](mailto:android@jochen-schmitt.com).
