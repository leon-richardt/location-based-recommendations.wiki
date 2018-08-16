# Set-Up
## API
Um Standort-Daten in Android nutzen zu können, gibt es zwei Möglichkeiten: Die Android-eigene Schnittstelle, und die Google-Play-Services-Schnittstelle (Details zur Einbindung auf [Google Developers](https://developers.google.com/android/guides/setup)). Letztere wird in der offiziellen Android-Dokumentation bevorzugt. 
Die Einbindung sollte kein großes Hindernis darstellen, da man die benötigten Libraries sehr selektiv auswählen kann (also light-weight). Auch auf der Benutzerseite sind die Google Play Services in aller Regel vorhanden.

## User-Berechtigung
Weiterhin muss die Berechtigung vom Nutzer eingeholt werden. Diese muss in der Manifest-Datei spezifiziert werden. Dafür gibt es zwei Möglichkeiten: `ACCESS_COARSE_LOCATION` für eine grobe Standortgenauigkeit (in etwa auf einen Häuserblock genau) oder `ACCESS_FINE_LOCATION` (so genau, wie man es z.B. aus Google Maps kennt). Für unsere Zwecke ist wahrscheinlich `ACCESS_FINE_LOCATION` angemessener.

# Implementation
Die Standort-Daten werden von einem [`FusedLocationProviderClient`](https://developers.google.com/android/reference/com/google/android/gms/location/FusedLocationProviderClient) verwaltet. Dieser kann sowohl auf Abruf den Standort zurückgeben, als auch periodische Standort-Updates verarbeiten. Über `getLastLocation()` (Java) / `lastLocation` (Kotlin) wird eine `Task` zurückgegeben, die dann z.B. mit `addOnSuccessListener(...)` bearbeitet werden kann.

Über `requestLocationUpdates(LocationRequest, LocationCallback, Looper)` können regelmäßige Updates angefordert werden. Dabei enthält die [`LocationRequest`](https://developers.google.com/android/reference/com/google/android/gms/location/LocationRequest) die Parameter für die Anfragen. In [`LocationCallback`](https://developers.google.com/android/reference/com/google/android/gms/location/LocationCallback) muss die Methode `onLocationResult(LocationResult)` überschrieben werden, um die Standort-Updates zu verarbeiten. Mit dem `Looper`-Parameter kann ein Thread spezifiziert werden, in dem der Callback ablaufen soll. Wird `null`angegeben, wird einfach der aufrufende Thread genommen. 

# Hilfreiche/Relevante Links
[Android Developers Guide zu Location Information](https://developer.android.com/training/location/index)

[Android Developers Guide zu Permissions](https://developer.android.com/guide/topics/permissions/overview)

[Dokumentation zum `FusedLocationProvider`](https://developers.google.com/android/reference/com/google/android/gms/location/FusedLocationProviderClient)