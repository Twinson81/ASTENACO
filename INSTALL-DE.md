# ASTENACO installieren — Deutsch

## 1. Windows-Gaming-PC vorbereiten

1. Die Setup-EXE ausschließlich von der [Projektseite](https://github.com/Twinson81/ASTENACO/releases) beziehen. Mit der SHA-256-Datei vergleichen (optional Windows PowerShell: `Get-FileHash .\ASTENACO-Setup-v2.0.0.exe -Algorithm SHA256`).
2. Die EXE normal starten. Deutsch oder Englisch und Installationsordner auswählen. Standard: `%LOCALAPPDATA%\ASTENACO\MobileLauncher`. Setup lädt benötigte Laufzeit und Bibliotheken sowie das offizielle Star Citizen SDK und erstellt eine Desktop-Verknüpfung. Internet erforderlich. Die EXE ist nicht digital signiert; Windows Smart App Control oder andere Sicherheitsfunktionen können sie blockieren. Keine Schutzfunktion pauschal deaktivieren. Bei einer Blockade nicht einfach eine fremde Kopie ausführen; im Zweifel die Installation abbrechen.
3. Rechtliche Informationen lesen und bestätigen. Der Launcher öffnet sich anschließend. Den Einrichtungsassistenten befolgen. Star Citizen LIVE- bzw. PTU-Spielordner auswählen und die Änderung der `user.cfg` bestätigen. ASTENACO sichert die vorhandene Datei und richtet ausschließlich die Telemetrie-Schalter `server.game.telemetry.enabled` und `server.game.telemetry.trigger.actions.enabled` ein. Star Citizen danach neu starten.
4. Star Citizen öffnen: **Options → Comms, FOIP, VR & Head Tracking → Game Telemetry / Game Telemetry Passphrase**. Telemetrie aktivieren und diese Passphrase in den Launcher eingeben (nicht dein RSI-Kontopasswort!). Sie wird auf dem Gaming-PC verschlüsselt gespeichert und kann später in den Einstellungen geändert werden.

## 2. Heimnetzwerk und Bridge

5. Mobile Plattform Android oder Apple auswählen. Die IPv4-Adresse des Gaming-PCs im gemeinsamen vertrauenswürdigen privaten Netzwerk auswählen. Bei der Einrichtung die Windows-Abfrage für die eingeschränkte Firewall-Regel bestätigen. Das Programm benötigt TCP 8791 vom lokalen Subnetz auf dem privaten Netzwerkadapter. Eine Umstellung von Öffentlich auf Privat erfolgt nur nach Bestätigung für ein vertrauenswürdiges Netz. Keine Router-Portfreigabe erforderlich. Gast-WLAN, Client-Isolation oder andere Firewalls können den Zugriff verhindern.
6. **Bridge starten**. „Web-Gerät verbinden“ öffnen. Falls gewünscht, in den Einstellungen „Mit Windows starten“ und „Bridge beim Öffnen des Launchers starten“ aktivieren. X minimiert den Launcher in den Windows-Infobereich; über dessen Rechtsklick-Menü kann man ihn komplett beenden.

## 3. Zertifikat und Web-App

7. Im Verbindungsassistenten das eigene Zertifikat exportieren: Android `.cer`, Apple `.mobileconfig`. Dateiname `ASTENACO-Local-…`. Datei privat auf das eigene Gerät übertragen. Nur die vom eigenen Gaming-PC erzeugte CA installieren, SHA-256-Fingerabdruck mit Launcher vergleichen, niemals private Schlüssel weitergeben. Bei Abweichung abbrechen. Die CA ist eine Vertrauensentscheidung; nach Ende der Nutzung entfernen.
8. Samsung/Android: **Einstellungen → Sicherheit und Datenschutz → Weitere Sicherheitseinstellungen → Von Gerätespeicher installieren → CA-Zertifikat → Trotzdem installieren → Download-Ordner → exportiertes ASTENACO-Zertifikat**. Die Menüs unterscheiden sich je nach Modell/Android; ggf. nach „CA-Zertifikat“ suchen.
9. iPhone/iPad: eigenes `.mobileconfig`-Profil installieren; unter **Einstellungen → Allgemein → Info → Zertifikatsvertrauenseinstellungen** das eigene Zertifikat vollständig vertrauen. Die Einrichtung wurde auf einem iPhone 14 Pro erfolgreich getestet. Ein iPad wurde noch nicht separat getestet.
10. Die im Launcher angezeigte QR-Adresse im Chrome- bzw. Safari-Browser öffnen. Falls die Kamera keine QR-Codes erkennt (z. B. bei einem älteren Android-10-Tablet), die vollständige im Launcher angezeigte HTTPS-Adresse einschließlich Port 8791 direkt in die Adresszeile des Browsers eingeben. Keine zusätzliche QR-App nötig. Keine Warnung wegen eines falschen Zertifikats ignorieren. Über Browsermenü bzw. Safari-Teilen „Zum Startbildschirm hinzufügen“ auswählen. Die App vom Startbildschirm öffnen.
11. Im Launcher den Einmal-Kopplungscode erzeugen, in der Web-App eingeben und koppeln. Der Code läuft nach fünf Minuten ab. Nur eigene Geräte koppeln. Der Launcher bleibt auf dem PC aktiv; eine ausgeschaltete Bridge lässt sich nicht von der Browser-App starten.

## 4. Spielen, Updates und Deinstallation

- Star Citizen muss laufen. Fehlende Spielaktionen und nicht unterstützte Sitz-/Schiffsfunktionen werden nicht freigeschaltet. Über das Zahnrad lassen sich Sprache, automatische/manuelle Umschaltung, Betriebsmodi, sichtbare Reiter, Farben und Körpermodell auswählen. Hoch- und Querformat werden unterstützt.
- Für künftige Web-Edition-Updates kann **Update installieren** verwendet werden, sofern ein passendes offizielles Update-ZIP veröffentlicht wird. Für die erste öffentliche Version 2.0.0 ist kein Update-ZIP erforderlich. Nicht für die alte native APK- oder private Linux-Edition verwenden.
- Falls die Verbindung abbricht: Bridge-Status, PC-IP, gemeinsames WLAN/Netz, Zertifikat und Kopplung prüfen. Falls nötig die Funktion „Netzwerk / Firewall reparieren“ nutzen. Nach einer IP-Änderung oder Ablauf kann ein neues Zertifikat erforderlich sein.
- Unter Einstellungen **ASTENACO deinstallieren**. Lokale Daten und eigene Firewall-Regeln nach Wunsch entfernen. Star Citizen, dessen user.cfg, gemeinsam genutztes Python und ältere gemeinsame Setup-Protokolle bleiben unberührt. Bei Bedarf die user.cfg-Sicherung prüfen und gezielt die Telemetrieeinstellungen zurücksetzen, ohne andere Änderungen zu überschreiben.
- Auf Mobilgerät Web-App/Startbildschirm-Verknüpfung, Website-Daten und das eigene CA-Zertifikat manuell entfernen.

Erfolgreiche Tests der Web-Edition laut Projektbetreiber: Windows 11, Lenovo-Tablet mit Android 10 (inklusive Deinstallation, Neuinstallation und neuem Zertifikat; manuelle Adresseingabe), Samsung Galaxy S24 und iPhone 14 Pro. Weitere Geräte und Funktionen sind nicht garantiert. Hilfe freiwillig, ohne zugesicherte Antwortzeiten: twinson@aon.at. [Rechtliche Hinweise](LEGAL-DE.txt).
