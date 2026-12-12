<div align="center">

<img src="./vistalune-cover.svg" alt="Vistalune von DG Studios" width="520">

# Vistalune für Android und Android TV

Live-TV, Filme und Serien aus deinen eigenen IPTV-Quellen.

**[Handy & Tablet herunterladen](https://github.com/daniel96865-a11y/vistalune-releases/releases/latest/download/Vistalune-Handy.apk)**　 ·　 **[Android TV & Google TV herunterladen](https://github.com/daniel96865-a11y/vistalune-releases/releases/latest/download/Vistalune-Android-TV.apk)**

[Versionshinweise zu 0.9.49](https://github.com/daniel96865-a11y/vistalune-releases/releases/tag/v0.9.49) · [Alle Versionen](https://github.com/daniel96865-a11y/vistalune-releases/releases)

</div>

## Neu in Version 0.9.49

Unter **Optionen** findest du die Einstellungen in fünf Gruppen mit eigenen Symbolen. Auf dem Handy kannst du die Gruppen aufklappen. Auf Android TV steht links die Auswahl und rechts siehst du die zugehörigen Einstellungen. Alle anderen Bereiche bleiben unverändert.

## Live-TV

Im Standardprofil startet Live-TV mit einer Sekunde Startpuffer. Bei älteren Xtream-Listen fragt Vistalune fehlende Formatangaben im Hintergrund beim Anbieter ab. Falls er nicht erreichbar ist, bleibt die Liste erhalten und die App versucht es beim nächsten Start erneut. Wenn der Anbieter TS und HLS freigibt und der Start hängen bleibt, probiert die App im Standardprofil nach etwa acht Sekunden das andere Format. Unter **Bild** kannst du beide Formate einzeln testen und siehst, wie viele Daten der Player empfangen und wie viel Spielzeit er gepuffert hat.

## Was läuft heute Abend?

Öffne **TV-Plan** und wähle **20:15**. Die TV-Zeitschrift zeigt dir, was heute zur Hauptsendezeit auf deinen Sendern läuft. Mit **Jetzt** kommst du zurück zum laufenden Programm.

| Das möchtest du tun | So geht’s in Vistalune 0.9.49 |
| --- | --- |
| Einen Titel finden | Öffne **Suche**. Die Gesamtsuche durchsucht Sender, Filme, Serien und das geladene TV-Programm für die nächsten 48 Stunden. |
| Beim Fernsehen umschalten | Öffne im Live-Player **≡** am Handy oder **Favoriten** am TV. Das Bild läuft weiter. Ohne Favoriten zeigt die Leiste alle verfügbaren Sender. |
| Die Restzeit sehen | Tippe ins Bild oder drücke **OK** auf der Fernbedienung. Die Playerleiste zeigt die laufende und nächste Sendung, sofern Programmdaten vorliegen. |
| Ein schwarzes Bild prüfen | Öffne **Bild** im Player. Dort findest du Hinweise zur Videospur und zu Verbindungsfehlern. |

## Erste Schritte

1. Lade oben die passende APK herunter und öffne sie auf deinem Gerät. Bestätige die Installation in Android.
2. Öffne **Quelle** und wähle **Xtream Codes**, **M3U/M3U8** oder **Direkter Stream**. Verwende nach Möglichkeit HTTPS.
3. Lade deine Liste und öffne **Live-TV**, **Filme** oder **Serien**. Für den TV-Plan brauchst du Programmdaten (EPG). Bei M3U kannst du dafür einen XMLTV-Link ergänzen.

Vistalune enthält keine Sender, Abos oder Zugangsdaten. Verwende nur Quellen, die du nutzen darfst.

## Updates

Unter **Optionen → App & Verlauf → Nach Updates suchen** kannst du jederzeit manuell prüfen, ob eine neue Version verfügbar ist. Android fragt vor der Installation nach. Installiere die passende APK über die vorhandene App, damit deine Einstellungen und Favoriten erhalten bleiben.

Die früheren Dateinamen mit „kanalblick“ bleiben für ältere Update-Links verfügbar. Für die Installation genügt eine der beiden oben verlinkten APKs. Die [aktuelle Veröffentlichung](https://github.com/daniel96865-a11y/vistalune-releases/releases/latest) enthält außerdem den Quellcode, die Lizenz und die Build-Hinweise zur FFmpeg-Audioerweiterung.

<details>
<summary>Frühere Oberfläche auf Handy und TV ansehen · Version 0.9.34</summary>

Die folgenden Aufnahmen zeigen Beispieldaten im Emulator. Die Oberfläche von 0.9.49 weicht davon ab.

**Android-Handy · Live-TV im Farbschema Schwarz-Weiß**

<img src="screenshots/vistalune-handy.jpg" alt="Vistalune auf dem Handy: Senderliste und Schwarz-Weiß-Navigation mit Pastell-Symbolen" width="300">

**Android TV · Live-TV im Farbschema Schwarz-Weiß**

<img src="screenshots/vistalune-android-tv.jpg" alt="Vistalune auf Android TV: kompakte Kopfzeile mit Pastell-Symbolen, Senderliste und TV-Programm unten" width="820">

</details>
