# Shopware-Produkt in Gutenberg einfügen

[English](Gutenberg-English) · [Alle Anleitungen](Deutsch)
![Produktsuche in den Gutenberg-Block-Einstellungen](https://raw.githubusercontent.com/deckerweb/connect-for-shopware/main/assets/screenshots/gutenberg-search-de.png)
*Block auswählen und im Bereich Produkt suchen. Neutrales Beispielprodukt; die Aufnahmen zeigen Version 1.1.2.*

**Vorher erledigen:** [Shop verbinden](Setup-Deutsch). Du benötigst die Berechtigung zum Bearbeiten des Beitrags.

## 1. Produktblock hinzufügen

1. Öffne **Beiträge → Erstellen** oder bearbeite einen bestehenden Beitrag beziehungsweise eine Seite.
2. Klicke an der gewünschten Stelle auf **+**.
3. Suche nach **Shopware** und wähle **Shopware-Produkt**.
4. Wähle den eingefügten Block aus. Fehlt rechts die Einstellungsleiste, öffne die **Einstellungen** des Editors und wechsle zum Tab **Block**.

## 2. Produkt suchen und auswählen

1. Gib im Bereich **Produkt** unter **Produkte suchen** einen Namen oder eine Artikelnummer ein. Ein leeres Suchfeld zeigt nicht den gesamten Katalog.
2. Verwende bei Bedarf **Vorherige Treffer / Nächste Treffer**.
3. Klicke für eine Familie auf **Produktfamilie wählen**, für ein Einzelprodukt auf **Produkt / Variante wählen**.
4. Für eine bestimmte Gebindegröße oder Farbe klicke auf **Variante wählen** und wähle anschließend die vollständige Kombination aus den Ergebnissen.

**Familie oder Variante?** Eine Familie passt zu einer allgemeinen Empfehlung; ihr Preis kann als „ab“ erscheinen. Wähle eine konkrete Variante, wenn sich dein Text auf eine bestimmte Größe oder Farbe bezieht. Preise kommen aus Shopware und werden in WordPress nicht neu berechnet.

## 3. Darstellung einstellen

![Ausgewähltes Produkt und Darstellungseinstellungen](https://raw.githubusercontent.com/deckerweb/connect-for-shopware/main/assets/screenshots/gutenberg-product-de.png)
*Das ausgewählte Produkt erscheint im Editor. Die Darstellungseinstellungen ändern das Shop-Produkt nicht.*

1. Öffne **Produktdarstellung** und wähle eine Vorlage oder schalte die einzelnen Angaben ein und aus.
2. Wähle unter **Position der Produktangaben** links, rechts oder unter dem Bild.
3. Wähle unter **Bilder** das **Coverbild** oder die **Produktgalerie**. Eine Galerie benötigt zusätzliche Medien aus dem Verkaufskanal.
4. Aktiviere bei Bedarf **Text**. Wähle unter **Textquelle** zwischen **Beschreibung**, **SEO-Kurztext** und **Eigener Text**. Bei eigener Textquelle trägst du deinen Text ein.
5. Aktiviere **Schaltfläche** und wähle unter **Darstellung des Produktlinks → Schaltfläche** einen Button oder alternativ **Textlink**. Bestimme **Buttontext** und **Produktlink öffnen in → Bestehendem Tab / Neuem Tab**. Lass die eigene Adresse leer, um die Shop-Adresse des Produkts zu verwenden.
6. Aktiviere bei Bedarf **Produktdetails-Tabs** und die einzelnen Tabs für Beschreibung, Datenblätter oder Hersteller. Ihre Inhalte hängen von den Shop-Daten ab.

## 4. Speichern und im Frontend prüfen

1. Klicke je nach Editorzustand auf **Speichern / Veröffentlichen / Aktualisieren**.
2. Öffne die Beitragsvorschau oder die öffentliche Seite.
3. Prüfe Bild, Variante, Preis, Steuerhinweis und Produktlink. Öffne den Link und kontrolliere das Zielprodukt im Shop.
4. Zum späteren Wechsel den Block auswählen und erneut suchen. **Diese Auswahl aktualisieren** lädt die Auswahl neu; Seiten- und CDN-Caches müssen gegebenenfalls zusätzlich geleert werden.

**Ergebnis:** Das Shop-Produkt steht in deinem redaktionellen Inhalt. Du legst kein zweites WordPress-Produkt an und pflegst dort keine Produktdaten.

## Welcher Block passt?

| Block | Einsatz |
| --- | --- |
| Shopware-Produkt | Eine Produktkarte oder ausführliche Produktdarstellung. |
| Shopware-Produktbutton | Einzelner Link oder Button zu einem Shop-Produkt. |
| Passende Shopware-Produkte | Mehrere dem Beitrag zugeordnete Produkte; [Zuordnung erklären](Related-Deutsch). |
| Shopware-Produktraster | Produkte aus einer dynamischen Shopware-Kategorie; [Raster anlegen](Grids-Deutsch). |

Bleibt ein Block leer, prüfe zuerst seine Auswahl und danach die gespeicherte Verbindung. Fehlende Galerien oder Tabs können an nicht gelieferten Verkaufskanal-Daten liegen. Theme-Stile beeinflussen das Ergebnis; siehe [Frontend-Beispiele](Examples-Deutsch).
