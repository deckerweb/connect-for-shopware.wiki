# Shopware-Shop verbinden

[English](Setup-English) · [Alle Anleitungen](Deutsch)
![Verbindungseinstellungen in WordPress](https://raw.githubusercontent.com/deckerweb/connect-for-shopware/main/assets/screenshots/setup-de.png)
*Die Shop-Adresse wird in WordPress eingetragen. Der Zugangsschlüssel bleibt in wp-config.php und wird hier nicht angezeigt. Neutrale Beispieldaten.*

**Du brauchst:** Zugriff auf den Shopware-Verkaufskanal, die Möglichkeit zum Bearbeiten der WordPress-Datei wp-config.php und ein WordPress-Administratorkonto. Wenn du keine Serverdateien verwaltest, übernimmt dein Serverbetreuer Schritt 2.

## 1. API-Schlüssel des Verkaufskanals in Shopware finden

1. Melde dich in der **Shopware-Administration** an.
2. Öffne **Verkaufskanäle** und wähle den Storefront-Verkaufskanal, den WordPress verwenden soll.
3. Scrolle in dessen Einstellungen zum Bereich **API-Zugang**.
4. Kopiere den vorhandenen **Zugangsschlüssel**. Hat der Kanal noch keinen Schlüssel, verwende die Funktion zum Erzeugen und speichere den Verkaufskanal.
5. Halte den Schlüssel für Schritt 2 bereit. In Schritt 4 verwendest du die Shop-Adresse dieses selben Verkaufskanals.

Benötigt wird der **Store-API-Schlüssel des Verkaufskanals**, kein Admin-API-Zugang unter Einstellungen → System → Integrationen. Einen vorhandenen Schlüssel zum Kopieren nicht neu generieren: Das Ersetzen kann andere Verbindungen unterbrechen.

[Shopware-Dokumentation zu Verkaufskanälen](https://docs.shopware.com/de/shopware-6-de/einstellungen/Verkaufskanaele). Beschriftung und Anordnung können je nach Shopware-Version abweichen.

## 2. Schlüssel in wp-config.php hinterlegen

1. Sichere die Datei `wp-config.php` deiner WordPress-Installation. Das ist eine Serverdatei, kein Beitrag und keine Theme-Einstellung.
2. Öffne sie im Dateimanager deines Hosters, per SFTP oder mit einem Servereditor.
3. Suche unten nach `/* That's all, stop editing! Happy publishing. */`. Bei deutschen Installationen kann der Kommentar übersetzt sein. Füge **oberhalb dieser Zeile**, im vorhandenen PHP-Code und vor dem Laden von `wp-settings.php`, Folgendes ein:

```php
// Erfundenes Beispiel. Den gesamten Wert durch deinen Verkaufskanal-Schlüssel ersetzen.
define( 'DW_SW_ACCESS_KEY', 'DEMO_ONLY_REPLACE_WITH_YOUR_SALES_CHANNEL_KEY' );
```

4. Ersetze den erfundenen Wert zwischen dem zweiten Anführungszeichenpaar durch deinen echten Schlüssel. Anführungszeichen und Semikolon bleiben stehen. Kein zusätzliches `<?php` einfügen. Gibt es bereits eine Definition von `DW_SW_ACCESS_KEY`, ändere diese, statt eine zweite hinzuzufügen.
5. Speichere die Datei und prüfe, ob WordPress weiterhin normal geöffnet werden kann.

**Ergebnis:** PHP kann den Schlüssel serverseitig lesen. Er gehört weder in einen Block noch in ein Plugin-Eingabefeld und wird nicht an Besucher ausgegeben. wp-config.php und Sicherungskopien privat halten und nicht in öffentliche Repositories aufnehmen.

## 3. Connect for Shopware installieren und aktivieren

1. Lade `connect-for-shopware-1.1.2.zip` aus dem [Release 1.1.2](https://github.com/deckerweb/connect-for-shopware/releases/tag/v1.1.2) herunter. Verwende das Plugin-ZIP, nicht GitHubs automatisch erzeugtes Quellarchiv.
2. Öffne in WordPress **Plugins → Installieren → Plugin hochladen**.
3. Wähle die ZIP-Datei, klicke auf **Jetzt installieren** und anschließend auf **Aktivieren**. Ist das Plugin bereits aktiv, geht es mit Schritt 4 weiter.

## 4. Verbindung in WordPress speichern

1. Öffne **Einstellungen → Connect for Shopware → Einstellungen**.
2. Trage unter **Shopware-Shop-URL** die öffentliche Storefront-Adresse ein, beispielsweise `https://shop.example.org`. Das ist eine erfundene Adresse: Verwende deine eigene, ohne `/admin` oder `/store-api`.
3. Lass **Store-API-URL (optional)** unter **Erweiterte Verbindungseinstellungen** bei einer normalen Installation leer. Das Plugin ergänzt `/store-api` automatisch.
4. Lass den Cache zum Einstieg auf **30 Minuten**.
5. Klicke auf **Änderungen speichern**.
6. Klicke unter **Verbindung und Diagnose** auf **Verbindung jetzt testen**.
7. Vergleiche Ergebnis, Sprache, Währung und Steuerdarstellung mit dem gewünschten Shop.

**Ergebnis:** Nach erfolgreichem Verbindungstest kannst du Shop-Inhalte suchen und einfügen. Der Schlüssel allein reicht nicht; die passende Shop-Adresse muss ebenfalls gespeichert sein.

![Verbindungstest und Diagnose](https://raw.githubusercontent.com/deckerweb/connect-for-shopware/main/assets/screenshots/setup-test-de.png)

## 5. Das erste Produkt einfügen

Öffne einen Beitrag, füge **Shopware-Produkt** hinzu, suche in den Block-Einstellungen ein Produkt, wähle es aus und speichere. Die bebilderten Schritte stehen unter [Gutenberg-Produkt einfügen](Gutenberg-Deutsch).

## Wenn die Verbindung nicht klappt

| Anzeige | Das prüfst du |
| --- | --- |
| Schlüssel fehlt | Steht die Definition in der aktiven WordPress-Installation vor wp-settings.php? |
| Zugang abgelehnt | Gehört der Schlüssel genau zu diesem Verkaufskanal? Wurde er ersetzt? |
| Keine Verbindung | Die endgültige öffentliche HTTPS-Adresse mit Standardport verwenden. Weiterleitungen und private/lokale Shop-Adressen werden nicht unterstützt. |
| Storefront erreichbar, API nicht | Bei Sprachpfad oder anderem API-Host die tatsächliche vollständige HTTPS-API-Adresse mit `/store-api` unter Erweiterte Verbindungseinstellungen eintragen. |
| Unerwartete Sprache oder Währung | Der anonyme Verkaufskanal-Kontext entscheidet; ein Sprachpfad in der URL allein schaltet ihn nicht um. |

Umgebungsvariablen, separate Geheimnisdateien und Multisite-Schlüssel erklärt die [erweiterte Referenz](Reference-Deutsch#installation-und-verbindung). Für den Standardweg oben reicht wp-config.php.
