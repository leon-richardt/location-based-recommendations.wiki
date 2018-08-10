# Set-Up
## API
Um Standort-Daten in Android nutzen zu können, werden die Google Play Services benötigt. (Details zur Einbindung auf [Google Developers](https://developers.google.com/android/guides/setup).) Sollte kein großes Hindernis sein, da man die benötigten Libraries sehr selektiv auswählen kann. Auch auf der Benutzerseite sind die Google Play Services in aller Regel vorhanden.

## User-Berechtigung
Weiterhin muss die Berechtigung vom Nutzer eingeholt werden. Diese muss in der Manifest-Datei spezifiziert werden. Dafür gibt es zwei Möglichkeiten: `ACCESS_COARSE_LOCATION` für eine grobe Standortgenauigkeit (in etwa auf einen Häuserblock genau) oder `ACCESS_FINE_LOCATION` (so genau, wie man es z.B. aus Google Maps kennt). Für unsere Zwecke ist wahrscheinlich `ACCESS_FINE_LOCATION` angemessener.