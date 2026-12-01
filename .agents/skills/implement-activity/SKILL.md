---
name: implement-activity
description: Analysiert in Aufgabe 2 von Übung 6 einen gesicherten Ausschnitt des Soll-Aktivitätsdiagramms und erweitert die bestehende Java-Anwendung nach Entscheidung und konkretem Auftrag des Teams.
---
# Einen modellierten Ablauf in Java weiterentwickeln

Es gelten [AGENTS.md](../../../AGENTS.md) und die Freigabe für [Aufgabe 2 von Übung 6](../../../kurs/uebung-06.md#aufgabe-2--verbessern-und-erweitern-sie-ihren-java-quellcode). Das Team verantwortet den Modellierungsumfang, die fachlichen Entscheidungen und die eigenen Tests. Erstelle oder korrigiere keine UML-Modelle und führe keine Git-Änderungen aus.

## Gesicherten Ausgangsstand prüfen

- Verwende ausdrücklich benannte Dateien, sonst `docs/06-aktivitaetsdiagramm/aktivitaet-soll.png`, `docs/06-aktivitaetsdiagramm/implementierungsumfang.md` und `docs/05-komponentenmodell/klassendiagramm.png`. Akzeptiere andere Pfade für die Umfangsnotiz und das erweiterte Klassendiagramm. Der Java-Einstiegspunkt ist `src/Main.java`.
- Prüfe einmal vom Repository-Wurzelordner aus, bevor du den Code analysierst. Ermittle `git rev-parse HEAD`. Prüfe die vier Eingabepfade mit `git ls-files --error-unmatch -- <Soll-PNG> <Umfangsnotiz> <Klassendiagramm> src/Main.java` und prüfe mit `git status --porcelain=v1 --untracked-files=all -- src/ <Soll-PNG> <Umfangsnotiz> <Klassendiagramm>`, dass keine offenen Änderungen an diesem Ausgangsstand vorliegen. Verwende repository-relative Pfade und zitiere Pfade mit Leerzeichen. Eine leere Statusausgabe bei erfolgreichen Abfragen bestätigt den gesicherten Dateistand. Das Team sichert Modell und Umfang in seinem Modellierungs-Commit. Wiederhole die Prüfung während der freigegebenen Umsetzung nicht für deine eigenen Änderungen.
- Beginne die Analyse erst, wenn der Git-Stand geprüft und beide Diagramme visuell auswertbar sind. Bei fehlender Eingabe, fehlgeschlagener Git-Prüfung oder insgesamt unlesbarem Bild nenne den betroffenen Pfad und den nächsten technischen Schritt, dann warte. Verwende bereits verfügbare Bildanhänge direkt und bitte bei fehlendem Bildzugriff um den `@Pfad`-Anhang. Rate keine unlesbaren Details. Lies ein Komponentendiagramm nur bei konkretem Bedarf und wenn das Team es benennt.

## Analysieren und Vorschläge besprechen

1. Lies die Umfangsnotiz und den relevanten Java-Code. Beginne beim benannten Aufruf oder bei `src/Main.java` und verfolge nur beteiligte Methoden. Kläre gezielt, wenn Ausschnitt oder Einstieg unklar sind. Respektiere einen bereits getesteten Ausgangsstand. Wenn das Team einen Startfehler meldet, unterstütze zunächst dessen Diagnose.
2. Benenne kurz, was im Ausschnitt bereits läuft, welche Aktionen oder Fehlerpfade fehlen und welche Verantwortlichkeiten für den Ausschnitt relevant sind. Nenne höchstens drei konkrete Vorschläge mit betroffener Klasse oder Methode, Nutzen und gegebenenfalls Auswirkungen auf die Modelle. Mache eine Modellabweichung als Entscheidung sichtbar.
3. Warte auf die Auswahl des Teams und einen konkreten Umsetzungsauftrag. Der Startauftrag zur Analyse allein erlaubt keine Dateiänderungen. Eine eindeutige Auswahl mit Umsetzungsauftrag in derselben Nachricht genügt.

## Ändern, testen und protokollieren

- Bearbeite nur den beauftragten Ausschnitt unter `src/`. Nutze die bestehende Projektstruktur und die Java-Standardbibliothek. Setze Vererbung, abstrakte Klassen oder Schnittstellen gezielt ein, wenn das Team dies beauftragt hat. Markiere Platzhalter und simuliertes Verhalten. Bewahre die Originalmodelle.
- Lass das Team vor dem Test für Erfolgs- und Alternativ- oder Fehlerpfad Ausgangszustand, Eingaben und Soll-Ergebnis festlegen. Ergänze bei Bedarf auf Auftrag die Aufrufe in `Main.java`. Das Team startet die Anwendung selbst und überprüft Ausgabe und Objektzustand. Wenn du zusätzlich etwas prüfst, nenne genau, was du ausgeführt hast.
- Führe auf Auftrag `docs/06-aktivitaetsdiagramm/implementierungsprotokoll.md`. Nenne den Ausgangscommit, Vorschläge und Gründe, die tatsächlichen Entscheidungen des Teams, umgesetzte Änderungen mit betroffenen Methoden, Auswirkungen auf Modelle und offene Funktionalität. Erhalte bestehende Einträge. Halte pro Test Ausgangslage, Eingaben, erwartetes und tatsächliches Ergebnis fest. Kennzeichne geplante oder nicht bestätigte Tests entsprechend. Übernimm keine vermuteten Ergebnisse.
- Übergib kurz die geänderten Stellen und die Tests, die das Team ausführen oder wiederholen soll. Der Soll-Ist-Vergleich und das spätere Ist-Diagramm sind eigene Schritte in Aufgabe 3.
