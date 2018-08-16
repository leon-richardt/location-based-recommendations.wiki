# Set-Up
## API
Möchte man beim Versenden von Benachrichtigungen Backwards Compatibility behalten, so sollte die Klasse [`NotificationCompat`](https://developer.android.com/reference/android/support/v4/app/NotificationCompat) genutzt werden. Zum Anzeigen der Benachrichtigung wird dann der [`NotificationManager`](https://developer.android.com/reference/android/app/NotificationManager) benötigt.

Ab API 26+ muss vor dem Verschicken der Benachrichtigung mindestens ein [`NotificationChannel`](https://developer.android.com/reference/android/app/NotificationChannel) eingerichtet werden. Jeder `NotificationChannel` kann in den Systemeinstellungen vom User einzeln konfiguriert werden. Auch auf Entwicklerseite lassen sich unterschiedlichen Channels verschiedene Berechtigungen zuweisen (zum Beispiel: Benachrichtigungen-LED aktivieren, Do-Not-Disturb bypassen, Anzeige auf dem Lockscreen). 

# Implementation
[`NotificationCompat.Builder`](https://developer.android.com/reference/android/support/v4/app/NotificationCompat.Builder) stellt ein Builder-Pattern bereit, mit dem Benachrichtigungen einfach zusammengestellt werden können. Für alle Methoden schaue man am besten in die Dokumentation. Hier sei noch kurz auf einige Methoden eingegangen:
- Mit `setSmallIcon(int)` **muss** ein Icon gesetzt werden, sonst crasht die App!
- Mit `setStyle(NotificationCompat.Style)` kann die Benachrichtigung weiter angepasst werden. Mögliche Parameter finden sich in der [Dokumentation](https://developer.android.com/reference/android/support/v4/app/NotificationCompat.Style).
- Mit `setContentIntent(PendingIntent)` wird spezifiziert, was bei einem Klick auf die Benachrichtigungen passieren soll. Hier kann jede Art von `PendingIntent` übergeben werden, aber es bietet sich in der Regel an, eine `Activity` zu öffnen. In diesem Fall muss man die `Intent.FLAG_ACTIVITY_NEW_TASK` übergeben.
- Mit `build()` erhält man dann eine `Notification` mit den gewünschten Eigenschaften.

Um die Benachrichtigung dann zu zeigen, muss man zunächst einen [`NotificationManagerCompat`](https://developer.android.com/reference/android/support/v4/app/NotificationManagerCompat#from) aus einem `Context` instanziieren. Auf diesem ruft man [`notify(int,  Notification)`](https://developer.android.com/reference/android/support/v4/app/NotificationManagerCompat#notify) auf.

Der erste Parameter, die ID der `Notification`, kann dabei durchaus interessant sein; zum Beispiel, wenn man die Benachrichtigung selber wieder entfernen (mit `cancel(int)`) oder aktualisieren möchte.

Startet man zum Beispiel eine `Activity` bei Klick auf die Benachrichtigung, so hat man wie gewohnt über `Intent.getExtras()` Zugriff auf die Extras. Dies sind allerdings die Extras des gewrappten `Intent`, nicht die des `PendingIntent`!

# Hilfreiche / Relevante Links
[Dokumentation zu `NotificationCompat`](https://developer.android.com/reference/android/support/v4/app/NotificationCompat)

[Dokumentation zum `NotificationManager`](https://developer.android.com/reference/android/app/NotificationManager)

[Dokumentation zum `NotificationChannel`](https://developer.android.com/reference/android/app/NotificationChannel)