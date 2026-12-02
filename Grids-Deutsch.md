# Dynamische Shopware-Produktgruppe anzeigen

[English](Grids-English) · [Alle Anleitungen](Deutsch)
**Voraussetzung:** [Shop verbinden](Setup-Deutsch). Die Gruppenregeln bleiben in Shopware; in WordPress wählst du die Kategorie aus, über die die Gruppe erreichbar ist.

## 1. Kategorie in Shopware vorbereiten

1. Öffne **Kataloge → Dynamische Produktgruppen** und erstelle oder prüfe die gewünschten Regeln.
2. Öffne **Kataloge → Kategorien** und wähle die dafür vorgesehene Kategorie.
3. Stelle deren Produktzuordnung auf eine dynamische Produktgruppe und wähle diese Gruppe aus.
4. Aktiviere die Kategorie, mache sie im gewünschten Verkaufskanal verfügbar und speichere.
5. Prüfe die Produkte der Kategorie im Shop.

## 2. Raster in WordPress einfügen

1. Bearbeite einen Beitrag oder eine Seite und füge **Shopware-Produktraster** ein.
2. Wähle den Block und öffne rechts die Block-Einstellungen.
3. Wähle die oben vorbereitete **Dynamische Shopware-Kategorie**.
4. Bestimme Produktanzahl, Spalten und eine verfügbare Shopware-Sortierung. Ohne Auswahl gilt der Shop-Standard.
5. Aktiviere bei Bedarf Seitennavigation und den Link zur Shop-Kategorie.
6. Speichere und öffne die Vorschau. Vergleiche die Auswahl mit der Kategorie im Shop.

**Ergebnis:** Shopware bestimmt Gruppenzugehörigkeit und Sortierung; WordPress zeigt das Ergebnis an. Spätere Änderungen erscheinen nach Ablauf des Connector-Caches und der Aktualisierung zusätzlicher Seiten-/CDN-Caches. Es handelt sich nicht um eine geplante Live-Synchronisierung.

**Kategorie fehlt?** Prüfe, ob sie aktiv ist, eine dynamische Produktgruppe verwendet und im konfigurierten Verkaufskanal erreichbar ist. Aktualisiere anschließend den Connector-Cache und öffne die Auswahl erneut. Regeln ohne passende Produkte liefern ein leeres Ergebnis.

In Bricks verwendest du das native Element **Shopware-Produktraster** mit derselben Kategorie. Siehe [Bricks](Bricks-Deutsch).
