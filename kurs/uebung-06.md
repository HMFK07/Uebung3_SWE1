Software Engineering 1 · Wintersemester 2026/2027

# Übungsblatt 6

Prof. Dr. Sebastian Dünnebeil, Hochschule München

In dieser Übung beschäftigen Sie sich mit der dynamischen Modellierung von Softwaresystemen und entwickeln Ihre bisherige Java-Anwendung weiter. Ausgangspunkt sind die Anwendungsfälle, Anforderungen und Modelle Ihrer Fallstudie (Fundbüro-Anwendung, Verleih-Plattform oder Repair Café) sowie der bereits erstellte Quellcode.

Sie modellieren zunächst den fachlich gewünschten Ablauf eines Anwendungsfalls in einem UML-Aktivitätsdiagramm. Anschließend erweitern und verbessern Sie Ihre Implementierung mit Unterstützung von GitHub Copilot. Abschließend leiten Sie aus dem Quellcode ein Aktivitätsdiagramm ab und vergleichen dieses mit Ihrem ursprünglichen Modell.

Arbeiten Sie in Ihrem bestehenden GitHub-Team-Repository weiter. Übernehmen Sie die aktuelle Lehrvorlage und legen Sie gemäß der [Anleitung zur Git-Teamarbeit](git-teamarbeit.md#vor-jeder-übung-vorlage-übernehmen-und-branch-anlegen) einen gemeinsamen Übungsbranch an, zum Beispiel `uebung-06-team`.

## Aufgabe 1 – Erstellen Sie ein UML-Aktivitätsdiagramm

Während Klassendiagramme die Struktur eines Softwaresystems und Zustandsdiagramme den Lebenszyklus eines Objekts beschreiben, werden Aktivitätsdiagramme zur Modellierung von Abläufen verwendet.

Wählen Sie einen Anwendungsfall Ihrer Fallstudie aus, der möglichst bereits teilweise in Ihrer Java-Anwendung implementiert ist. Erweitern bzw. konkretisieren Sie den bisher betrachteten Ablauf, beispielsweise um alternative Abläufe, zusätzliche Aktionen oder die Behandlung von Fehlerfällen. Orientieren Sie sich dabei an Ihren Anforderungen und dem strukturierten Anwendungsfall aus den bisherigen Übungen.

1. Identifizieren Sie die Aktionen, die zur Durchführung des Anwendungsfalls erforderlich sind, und bringen Sie diese in eine sinnvolle Reihenfolge.
2. Verbinden Sie die Aktionen durch Kontrollflüsse und fügen Sie einen Initialknoten sowie geeignete Endknoten hinzu.
3. Identifizieren Sie Entscheidungspunkte und modellieren Sie die möglichen alternativen Abläufe. Beschriften Sie die ausgehenden Kontrollflüsse mit geeigneten Bedingungen (Guards) und führen Sie alternative Pfade, sofern erforderlich, wieder zusammen.
4. Berücksichtigen Sie mindestens einen alternativen Ablauf oder Fehlerfall. Modellieren Sie Wiederholungen und parallele Abläufe, sofern diese fachlich sinnvoll sind.
5. Verwenden Sie Aktivitätspartitionen (Swimlanes), um die Aktionen den beteiligten Akteuren bzw. Systemen zuzuordnen. Überlegen Sie, welche Aktionen innerhalb und welche außerhalb Ihres Softwaresystems stattfinden.
6. Überprüfen Sie, ob das Aktivitätsdiagramm zu Ihren Anforderungen und Ihrem Anwendungsfall passt. Wählen Sie für die Implementierung einen zusammenhängenden Ausschnitt mit einem Erfolgs- und einem Alternativ- oder Fehlerpfad. Verfolgen Sie diese beiden Pfade später in den Tests und im Ist-Diagramm.

Beispiele für geeignete Anwendungsfälle sind:

- Fundbüro-Anwendung: Einen gefundenen Gegenstand zurückgeben.
- Verleih-Plattform: Einen Gegenstand reservieren und ausleihen.
- Repair Café: Eine Reparaturanfrage bearbeiten und einen Termin vereinbaren.

Ihr Klassen- und Komponentendiagramm aus Übung 5 kann Ihnen bei der Zuordnung der Verantwortlichkeiten helfen. Sie müssen jedoch nicht sämtliche Komponenten in Ihrem Aktivitätsdiagramm berücksichtigen.

**Wichtig** – Erstellen und überprüfen Sie das Aktivitätsdiagramm ohne KI-Unterstützung. Sie können das Diagramm handschriftlich oder mit einem Modellierungswerkzeug wie Miro erstellen. Speichern Sie es als gut lesbare Bilddatei unter `docs/06-aktivitaetsdiagramm/aktivitaet-soll.png`. Halten Sie den ausgewählten Implementierungsumfang und die zugehörige Anforderung bzw. den Anwendungsfall kurz fest, beispielsweise in `docs/06-aktivitaetsdiagramm/implementierungsumfang.md`. Committen Sie das Soll-Modell und die Notiz vor Aufgabe 2. Die bisherige Java-Version muss in diesem Git-Stand enthalten sein. Bereits gesicherter Quellcode ist automatisch Teil des Stands.

## Aufgabe 2 – Verbessern und erweitern Sie Ihren Java-Quellcode

In den vergangenen Übungen haben Sie ein Klassendiagramm in Java-Quellcode überführt und Ihr Softwaredesign um weitere Konzepte der Objektorientierung ergänzt. Überprüfen Sie nun, wie sich der in Aufgabe 1 modellierte Ablauf mit Ihrer bestehenden Implementierung realisieren lässt.

Verwenden Sie dazu [implement-activity](../.agents/skills/implement-activity/SKILL.md) im Copilot-Terminal Ihrer Entwicklungsumgebung. Stellen Sie dem Agenten Ihr Aktivitätsdiagramm, das erweiterte Klassendiagramm aus Übung 5 und den bestehenden Quellcode zur Verfügung. Geben Sie den in Aufgabe 1 gewählten Implementierungsumfang an. Das Komponentendiagramm kann bei Bedarf als zusätzliche Orientierung dienen.

### Mit Copilot starten

Starten Sie Ihre bisherige Anwendung über [`Main.java` in IntelliJ](uebung-04.md#intellij-idea-standardweg). Falls sie nicht startet, klären Sie den Ausgangsstand vor der Erweiterung. Starten Sie danach im Terminal des Team-Repositorys mit `copilot` eine neue Sitzung. Geben Sie den Auftrag als eine Nachricht ein. Verwenden Sie für beide Bilder `@` mit dem Dateipfad und wählen Sie den passenden Vorschlag mit **Tab**. Passen Sie die Pfade an Ihre Ablage an.

```text
/implement-activity Analysiere den Ausschnitt laut docs/06-aktivitaetsdiagramm/implementierungsumfang.md. Beginne beim relevanten Aufruf in src/Main.java und nenne bis zu drei begründete Vorschläge. @docs/06-aktivitaetsdiagramm/aktivitaet-soll.png @docs/05-komponentenmodell/klassendiagramm.png
```

Prüfen Sie, ob Copilot beide Bilder als Anhänge erkennt. Folgt eine Freigabeabfrage für Git, prüfen Sie, ob nur der Ausgangsstand gelesen wird. Hinweise zu Bildanhängen und zur Anzeige installierter Skills (`/skills list`) stehen in der [Copilot-Hilfe zu Übung 5](uebung-05.md#modell-review-mit-copilot).

### 1. Analysieren Sie Ihre bisherige Implementierung

Lassen Sie den Agenten den für Ihren Ablauf relevanten Quellcode analysieren. Überlegen Sie gemeinsam:

- Welche Aktionen des ausgewählten Ablaufs sind bereits implementiert?
- Welche Methoden, Entscheidungen oder Fehlerbehandlungen fehlen noch?
- Sind die Verantwortlichkeiten der Klassen sinnvoll verteilt?
- Welche Verbesserungen des Quellcodes oder des bisherigen Softwaredesigns sind sinnvoll?

Der Agent soll nicht nur fehlende Funktionen identifizieren, sondern auch konkrete Verbesserungsvorschläge für die vorhandene Implementierung unterbreiten. Dazu können beispielsweise die Verlagerung von Methoden in andere Klassen, eine bessere Kapselung, die Vermeidung redundanten Quellcodes oder der sinnvolle Einsatz von Vererbung und Schnittstellen gehören.

### 2. Diskutieren und implementieren Sie die Verbesserungen

Lassen Sie sich zunächst bis zu drei konkrete Vorschläge mit ihren Begründungen erläutern. Entscheiden Sie im Team, welche Vorschläge Sie übernehmen, verändern oder zurückstellen möchten. Der Agent darf auch Änderungen vorschlagen, die von Ihrem bisherigen Klassen- oder Aktivitätsdiagramm abweichen. Diskutieren Sie in diesem Fall insbesondere, warum eine Abweichung sinnvoll sein könnte und welche Auswirkungen sie auf Ihre Modelle hat.

Beauftragen Sie den Agenten anschließend mit der Umsetzung der ausgewählten Verbesserungen und der funktionalen Erweiterung. Es genügt, einen kleinen, zusammenhängenden Ausschnitt des modellierten Ablaufs zu realisieren. Eine vollständige Implementierung Ihres Komponentenmodells ist nicht erforderlich. Verwenden Sie die neuen Konzepte der Objektorientierung dort, wo sie einen konkreten Nutzen für Ihren Entwurf haben.

Eine grafische Benutzeroberfläche, eine Datenbank oder externe Dienste sind noch nicht erforderlich. Noch nicht realisierte Aktionen oder simulierte Funktionalitäten müssen als solche erkennbar bleiben.

### 3. Testen Sie Ihre Klassen und Methoden

Verwenden Sie weiterhin die Klasse `Main.java` als Einstiegspunkt und einfache Testumgebung. Erzeugen Sie geeignete Objekte und rufen Sie die Methoden Ihrer Klassen auf, um den implementierten Ablauf zu überprüfen.

Legen Sie vor der Ausführung für mindestens zwei Testfälle die Ausgangssituation, die Eingaben und das erwartete Ergebnis fest. Berücksichtigen Sie einen erfolgreichen Ablauf und mindestens einen alternativen Ablauf oder Fehlerfall. Lassen Sie die Testaufrufe bei Bedarf mit Unterstützung des Agenten ergänzen. Starten Sie das Programm selbst in Ihrer Entwicklungsumgebung und vergleichen Sie die erwarteten Ergebnisse mit der tatsächlichen Ausgabe. Überprüfen Sie auch, ob sich der Zustand der beteiligten Objekte wie erwartet ändert.

Erklären Sie sich gegenseitig, welche Methoden beim jeweiligen Testfall aufgerufen werden und welche Klasse für welche Aktion verantwortlich ist. Wenn erforderlich, verbessern Sie den Quellcode in einer weiteren Iteration und führen Sie die betroffenen Tests erneut aus.

### 4. Dokumentieren Sie die vorgenommenen Änderungen

Lassen Sie den Agenten ein kurzes Implementierungsprotokoll unter `docs/06-aktivitaetsdiagramm/implementierungsprotokoll.md` führen. Es soll die Vorschläge und Entscheidungen des Teams sowie die vorgenommenen Änderungen nachvollziehbar festhalten. Prüfen und ergänzen Sie das Protokoll selbst.

Verwenden Sie beispielsweise folgende Struktur:

| Vorschlag und Begründung | Entscheidung des Teams und Begründung | Umsetzung / betroffene Klassen und Methoden | Auswirkung auf die bisherigen Modelle |
|---|---|---|---|
| | | | |

Dokumentieren Sie auch zurückgestellte oder verworfene Vorschläge. Halten Sie zusätzlich die tatsächlich ausgeführten Tests, ihre erwarteten und tatsächlichen Ergebnisse sowie noch offene Funktionalitäten fest. Nicht ausgeführte Tests sind als solche zu kennzeichnen.

**Wichtig** – Die fachlichen und gestalterischen Entscheidungen treffen Sie selbst. Der Agent darf den Quellcode erst auf Ihren konkreten Auftrag hin verändern. Bewahren Sie die ursprünglichen UML-Diagramme als Vergleichsgrundlage für Aufgabe 3 auf.

Sichern Sie Ihren erweiterten und getesteten Quellcode einschließlich des Implementierungsprotokolls in einem weiteren Commit im Team-Repository.

## Aufgabe 3 – Erstellen Sie aus Ihrem Quellcode ein Aktivitätsdiagramm mit PlantUML

UML-Diagramme können sowohl für den Entwurf als auch für die Analyse und Dokumentation bestehender Softwaresysteme verwendet werden. Die Ableitung eines Modells aus einer vorhandenen Implementierung ist eine Form des Reverse Engineering.

Verwenden Sie PlantUML, um den in Aufgabe 2 implementierten Ablauf in einem UML-Aktivitätsdiagramm darzustellen. PlantUML ermöglicht es, UML-Diagramme textuell zu beschreiben und anschließend grafisch anzuzeigen.

1. Starten Sie aus dem getesteten, committeten Code-Stand eine neue Copilot-Sitzung. Benennen Sie die Methode, die einen Durchlauf des fachlichen Ablaufs startet, und die relevanten Java-Dateien. Steht die fachliche Logik direkt in `Main.java`, grenzen Sie den betreffenden Abschnitt ab. Die aufeinanderfolgenden Testaufrufe und Testdaten gehören zum Testprogramm. Geben Sie für die Ableitung nur den relevanten Code an. Das Ist-Diagramm zeigt dessen tatsächlich implementiertes Verhalten.
2. Speichern Sie die erzeugte Datei unter `docs/06-aktivitaetsdiagramm/aktivitaet-ist.puml`. Zeigen Sie das Diagramm mit PlantUML an und exportieren Sie es als PNG oder SVG.
3. Überprüfen Sie das erzeugte Aktivitätsdiagramm selbst anhand des Quellcodes. Verfolgen Sie mindestens den erfolgreichen und den alternativen bzw. fehlerhaften Ablauf Ihrer Tests. Achten Sie insbesondere auf Entscheidungen, Bedingungen, Methodenaufrufe und gegebenenfalls Schleifen. Lassen Sie fehlerhafte Darstellungen korrigieren, ohne den Quellcode zu verändern.
4. Vergleichen Sie das aus dem Quellcode erzeugte Aktivitätsdiagramm (Ist-Modell) mit Ihrem eigenständig erstellten Aktivitätsdiagramm (Soll-Modell) aus Aufgabe 1. Berücksichtigen Sie dabei den in Aufgabe 1 ausgewählten Implementierungsumfang sowie die in Aufgabe 2 getroffenen Entscheidungen.

Diskutieren Sie folgende Fragen:

- Welche Teile des Soll-Ablaufs sind bereits umgesetzt, welche noch nicht?
- Welche Unterschiede ergeben sich durch die unterschiedlichen Abstraktionsebenen von fachlichem Ablauf und Quellcode?
- Welche Abweichungen entstanden durch bewusst gewählte Vereinfachungen oder Verbesserungen während der Implementierung?
- Welche Erkenntnisse aus der Implementierung würden Sie bei einer Weiterentwicklung Ihrer Modelle berücksichtigen?

Dokumentieren Sie selbst mindestens drei Erkenntnisse aus dem Vergleich. Unterscheiden Sie zwischen noch nicht implementierten Funktionen, bewusst getroffenen Entwurfsentscheidungen und Fehlern im Modell oder Quellcode. Nicht jede Abweichung zwischen den beiden Diagrammen ist ein Fehler.

**Beispielauftrag für Copilot:**

```text
Analysiere einen Durchlauf des Ablaufs [Name] aus dem getesteten Git-Stand.
Beginne bei [Klasse.Methode oder Abschnitt] und lies nur [relevante Java-Dateien].
Erstelle ein UML-Aktivitätsdiagramm mit PlantUML, das ausschließlich
das tatsächlich implementierte Verhalten abbildet.
Berücksichtige vorhandene Entscheidungen, Schleifen und Fehlerpfade.
Kennzeichne im Kommentar, was sich nicht eindeutig aus dem Code ableiten lässt.
Speichere die Datei unter
docs/06-aktivitaetsdiagramm/aktivitaet-ist.puml.
Bearbeite ausschließlich diese PlantUML-Datei. Nutze keine anderen Modelle.
```

### PlantUML anzeigen und exportieren

Installieren Sie in IntelliJ unter **Settings → Plugins → Marketplace** das [PlantUML-Plugin](https://plugins.jetbrains.com/plugin/7017-plantuml4idea/). Öffnen Sie `aktivitaet-ist.puml`, zeigen Sie die Vorschau im PlantUML-Fenster an und exportieren Sie `aktivitaet-ist.png` oder `aktivitaet-ist.svg` in denselben Ordner. Prüfen Sie die Vorschau nach Änderungen an der `.puml`-Datei und aktualisieren Sie das Bild.

Alternativ verwenden Sie die [lokale PlantUML-Kommandozeile](https://plantuml.com/command-line). Laden Sie die [PlantUML-JAR](https://plantuml.com/download) herunter und führen Sie im Repository-Ordner aus:

```bash
java -Djava.awt.headless=true -jar "<Pfad zu plantuml.jar>" --svg docs/06-aktivitaetsdiagramm/aktivitaet-ist.puml
```

[PlantUML-Syntax für Aktivitätsdiagramme](https://plantuml.com/de/activity-diagram-beta)

## Abgabe

Speichern Sie die Ergebnisse in Ihrem GitHub-Team-Repository. Folgende Dateien bzw. Artefakte sollen vorliegen:

- Eigenständig erstelltes Soll-Aktivitätsdiagramm mit ausgewähltem Implementierungsumfang.
- Erweiterter Java-Quellcode einschließlich ausführbarer `Main.java` unter `src/`.
- Implementierungsprotokoll mit Verbesserungsvorschlägen, Entscheidungen, Modellabweichungen und Testergebnissen.
- Aus dem Quellcode abgeleitetes Ist-Aktivitätsdiagramm als PlantUML-Datei und gerendertes Bild.
- Kurze Dokumentation des Soll-Ist-Vergleichs, z. B. unter `docs/06-aktivitaetsdiagramm/vergleich.md`.

Die ursprüngliche Modellierung, die anschließende Implementierung und der abschließende Vergleich müssen anhand [getrennter Git-Commits](git-teamarbeit.md#übung-6--soll-modell-java-erweiterung-und-ist-vergleich) nachvollziehbar bleiben. Pushen Sie die Commits ins Team-Repository und verwenden Sie den [Pull-Request- und Team-Review-Ablauf](git-teamarbeit.md#nach-der-übung-pull-request-und-review).
