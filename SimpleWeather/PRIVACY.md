# SimpleWeather Privacy Policy

Last updated 1 December 2026.

SimpleWeather provides weather forecasts and Android home-screen widgets. The app has no user accounts, advertising, analytics, or tracking.

## Location and online services

**Current location** is optional. When Android grants approximate location access, SimpleWeather can obtain a position while you use the app. It stores the last usable position and, when available, a place name on your device.

If you allow background location, SimpleWeather can also check your approximate position during its roughly hourly widget refresh while the app is closed. It does this only when at least one Current Location widget is installed and Android location services are on. SimpleWeather does not track your location continuously. Android 10 and later let you grant or revoke background access separately in Android app settings. Earlier Android versions grant foreground and background location access together.

If you decline or revoke only background access, the app can still obtain a position while you use it. Current Location widgets can continue refreshing weather at the stored position while the remaining location permission is valid. If all location access is revoked or a temporary grant expires, the app stops acquiring a position and stops making new forecast or name requests with the stored device coordinates. Requests already in progress may have sent coordinates and may complete. The stored position, matching cached weather, and widget selections stay on your device. Fixed saved places continue to refresh independently.

SimpleWeather sends forecast coordinates to Open-Meteo over HTTPS for saved places and Current Location. Place searches send your search text and the app’s language. To display translated names, the app can also send a saved place’s provider ID and the requested language.

Open-Meteo says its free API may collect IP addresses for operations and abuse prevention. Its troubleshooting server logs may contain coordinates and are deleted after 90 days. [Open-Meteo terms and privacy information](https://open-meteo.com/en/terms#privacy)

While location permission is granted, SimpleWeather can pass the stored position and the app’s language to Android Geocoder to get a nearby place name. The geocoding service depends on your device and may make a network request. If Google provides the service on your device, see its privacy policy. [Android Geocoder](https://developer.android.com/reference/android/location/Geocoder) · [Google Privacy Policy](https://policies.google.com/privacy)

## Storage, export, and deletion

SimpleWeather keeps saved places and their order, app settings, widget configurations, the last usable device position, place labels, and cached forecasts on the device. Caches let you view previously downloaded weather offline. Forecasts are refreshed as needed, and old hourly entries are pruned as the cache is used. The last position can remain stored until replaced or the app’s storage is cleared.

You can export or import saved places as JSON through Android’s file picker. An export includes saved place details such as names and coordinates. It excludes the last device position, weather caches, preferences, and widget settings. You choose the file location, which may be an external or cloud storage provider subject to its own policy.

SimpleWeather disables automatic Android app-data backup. Its rules exclude its internal app data from both cloud backup and Android device transfer. Device manufacturers may handle transfer differently. Android manages permission grants and may independently restore system settings such as the app language.

You can delete saved places after removing or reassigning any widgets that use them. Removing or reassigning the last Current Location widget stops periodic widget requests for your position and background position checks. To remove all local app data, including the stored device position and caches, clear SimpleWeather’s storage in Android Settings or uninstall the app. Delete exported files separately from the location or provider where you saved them. Clearing app data or uninstalling does not delete those files or logs held by service providers.

## Privacy contact

For privacy questions or requests, email [android@jochen-schmitt.com](mailto:android@jochen-schmitt.com).
