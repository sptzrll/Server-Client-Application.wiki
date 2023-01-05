Die Verbindung zwischen dem Client und dem Server erfolgt durch den Port 8080. Da der Server lokal läuft, sind ausschließlich Localhost-Adressen erlaubt.

Der Server stellt folgende Dienste bereit:

* GET Time - gibt aktuelle Serverzeit in Format HH:MM.SS zurück
* GET Date - gibt heutiges Datum in Format DD.MM.YYYY zurück
* ADD <int> <int> - schickt die Summe von zwei eingegebenen ganzen Zahlen zurück
* SUB <int> <int> - liefert das Ergebnis der Subtraktion zwei ganzen Zahlen zurück
* MUL <int> <int> - berechnet das Produkt zwei ganzen Zahlen
* DIV <int> <int> - schickt das Ergebnis der Division zwei ganzen Zahlen zurück
* ECHO <String> - Antwortet mit <String>
* DISCARD - verwirft alle empfangenen Daten
* PING - antwortet mit PONG
* HISTORY - schickt alle gestellten Anfragen zurück
* HISTORY <int> - zeigt <int> letzte Anfragen an den Server
* EXIT - schließt die Verbindung zwischen dem Client und dem Server