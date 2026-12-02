# Passende Produkte zu einem Beitrag anzeigen

[English](Related-English) · [Alle Anleitungen](Deutsch)
![Produkte im redaktionellen Inhalt](https://raw.githubusercontent.com/deckerweb/connect-for-shopware/main/assets/screenshots/example-editorial-de.png)
*Für diese Anleitung bereitgestelltes deutsches Frontend-Beispiel. Layout und umgebende Texte gehören zur Website.*

**Voraussetzung:** [Shop verbinden](Setup-Deutsch). Die Redaktion wählt passende Produkte aus; das Plugin leitet sie nicht automatisch aus dem Beitragstext ab.

## Produkte in Gutenberg zuordnen und anzeigen

1. Bearbeite den Beitrag oder die Seite.
2. Füge über **+** den Block **Passende Shopware-Produkte** ein.
3. Wähle den Block und öffne rechts **Block → Passende Produkte**.
4. Suche nach Produktname oder Artikelnummer und wähle eine Familie oder Variante. Wiederhole das für weitere Produkte.
5. Bestimme mit den Pfeilen nach oben/unten die Reihenfolge. **Entfernen** löst eine Zuordnung.
6. Stelle die Abschnittsüberschrift und die Darstellung ein.
7. Speichere den Beitrag und öffne die Frontend-Vorschau.

Alternativ ordnest du unter **Beitrag/Seite → Shopware-Produkte** in der Dokument-Seitenleiste Produkte zu. Block und Dokumentbereich verwenden dieselben Artikelzuordnungen. Im klassischen Editor nutzt du die Box Shopware-Produkte und speicherst den Beitrag.

**Ergebnis:** Dieser Beitrag liefert seine ausgewählten Produkte an die Anzeige passender Produkte. Ohne Zuordnung bleibt sie leer. Im Bricks-Single-Template verwendest du **Passende Shopware-Produkte** und einen Vorschau-Beitrag mit gespeicherten Zuordnungen; siehe [Bricks](Bricks-Deutsch).

## Vorhandene Zuordnungen finden und prüfen

1. Öffne **Einstellungen → Connect for Shopware → Produktverwendung**.
2. Suche den Beitrag und öffne ihn über den Bearbeitungslink, um die Auswahl zu ändern.
3. Mit **Gespeicherte Auswahl prüfen** prüfst du die Verfügbarkeit. Erst diese Aktion fragt den Shop ab; sie löscht oder ersetzt keine Zuordnung.
4. Speichere Änderungen im Beitrag und lade bei Bedarf dessen Vorschau neu.

Die Übersicht erkennt auch native Blöcke und gespeicherte Bricks-Auswahlen. Globale Component-Definitionen und dynamische Laufzeitwerte werden nicht aufgelöst. Grenzen und gezielte Aktualisierung erklärt die [Referenz](Reference-Deutsch#produktverwendung-und-alltagshilfen).
