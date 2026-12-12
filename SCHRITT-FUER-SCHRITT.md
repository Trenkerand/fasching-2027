# Fasching 2027 – Version 6

## Update
1. Bestehende SQLite-Datenbank sichern (inklusive WAL oder konsistentes SQLite-Backup).
2. Dateien in dasselbe GitHub-Repository hochladen. Bestehenden Render-Dienst und Persistent Disk behalten. DATA_DIR unverändert lassen.
3. Deploy abwarten und Logs prüfen. Neue Statusspalten werden beim Start ergänzt; vorhandene Zahlungen bleiben erhalten. Frühere erfolgreich versandte Anmeldebestätigungen werden als bestätigt übernommen.
4. Testanmeldung durchführen. Die Website speichert direkt in SQLite, ohne SMTP. Es werden auch keine automatischen internen Anmeldemails mehr verschickt.
5. Im Veranstalterbereich Prüfen wählen, Namen öffnen, Teilnahme bestätigen anklicken. Im E-Mail-Programm absenden und danach Teilnahme bestätigt anhaken. Zahlung bestätigen funktioniert ebenso; Bezahlt anhaken färbt die Zeile grün.
6. Das Standard-E-Mail-Programm muss eingerichtet sein. Die Website kann nicht erkennen, ob eine Mail tatsächlich abgesendet wurde.

## Neue Installation
GitHub-Repository mit allen Dateien erstellen, auf Render als Blueprint verbinden. Persistent Disk und DATA_DIR laut render.yaml verwenden. DASHBOARD_PASSWORD und SESSION_SECRET sicher setzen. GMX_EMAIL und GMX_APP_PASSWORD sind nur für IMAP-Nachrichtenabruf erforderlich. IMAP bei GMX aktivieren. Kein SMTP nötig.

80 Plätze je Umzug; doppelte Namen pro Umzug werden abgelehnt. Nachrichtenabruf weiterhin automatisch und manuell. Externe E-Mails werden heuristisch erkannt; unklare Fälle kontrollieren. Live-Betrieb und Migration vor produktiver Nutzung testen.

## Version 7
Teilnehmer werden nach normalisiertem Namen und E-Mail gruppiert. Unterschiedliche E-Mail-Adressen bleiben getrennt. Teilnahme und Zahlung haben unabhängige E-Mail-Auswahlen und gespeicherte Statusfelder. Absage zuerst per E-Mail vorbereiten und versenden, anschließend ausgewählte Umzüge löschen. Mailto öffnet das lokale E-Mail-Programm; der Versand ist nicht überprüfbar. Die Datenbank bleibt unverändert. Vor Update sichern.

## Version 8
Absage-E-Mail manuell im Mailprogramm senden, danach Löschung bestätigen. Auch Entfernen aus Nachrichten führt zur Teilnehmeransicht. Smartphone-Layout mit gestapelten Umzugskarten. Server und Datenbank unverändert.

## Version 9
Neue Anmeldungen lösen wieder eine Benachrichtigung an Fasching.2027@gmx.de aus. GMX SMTP benötigt funktionierenden Zugang und einen Host, der SMTP erlaubt. Alternativ in Render RESEND_API_KEY und NOTIFY_FROM (verifizierte Absenderadresse bei Resend) setzen. Dann wird HTTPS statt SMTP verwendet. Ohne diese Einstellungen bleibt GMX SMTP aktiv. Fehler stehen in den Render-Logs; die Anmeldung bleibt gespeichert. Keine automatische Wiederholung. Teilnehmerbestätigungen bleiben manuell. Statistik im Veranstalterbereich: Namensschätzung mit begrenzter Vornamensliste, unbekannte Namen grau; Altersgruppen anhand der angegebenen Alterswerte. Keine Datenbankänderung. Vor Update sichern.

## Version 10
Peterskirchen ist abgesagt; neue Anmeldungen und neue Mailimporte dafür sind gesperrt. Bestehende Anmeldungen bleiben zur Bearbeitung erhalten. Finanzen im geschützten Dashboard: 10 Euro je aktiver Teilnahme, Zahlungseingänge anhand des Bezahlt-Status, geplante und tatsächliche Ausgaben, freiwilliger Name, Rückzahlungsstatus. Neue Tabelle finance_expenses wird automatisch angelegt. Abgesagte bezahlte Teilnahmen werden separat angezeigt; vor Löschung Rückzahlung klären, da die Löschung auch den bisherigen Zahlungsstatus entfernt. Interne Übersicht, keine steuerliche EÜR. Vor Update Datenbank sichern. Live-Test erforderlich.
