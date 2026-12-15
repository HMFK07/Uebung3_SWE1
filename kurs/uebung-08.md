Software Engineering 1 · Wintersemester 2026/2027

# Übungsblatt 8 – Softwarearchitektur und Schnittstellen

Prof. Dr. Sebastian Dünnebeil, Hochschule München

Sie entwickeln Ihren HTML-Klick-Prototypen aus Übung 7 zu einer integrierten Anwendung weiter. Dazu verwenden Sie die vorhandene Java-Fachlogik aus Übung 6 und das Komponentendiagramm aus Übung 5. Ziel ist ein kleiner, tatsächlich ausführbarer Ablauf aus Ihrem geplanten Release R1. Sie müssen nicht die gesamte modellierte Architektur implementieren.

Übernehmen Sie die Lehrvorlage gemäß der [Git-Anleitung](git-teamarbeit.md#vor-jeder-übung-vorlage-übernehmen-und-branch-anlegen) in Ihr bestehendes Team-Repository und arbeiten Sie auf `uebung-08-team`. Starten Sie [`Main.java`](uebung-04.md#intellij-idea-standardweg) und öffnen Sie Ihren bisherigen Klick-Prototypen im Browser.

## Aufgabe 1 – Komponenten und Schnittstellen entwerfen (ohne KI)

Wählen Sie gemeinsam einen kleinen, durchgängigen Ablauf aus R1, möglichst passend zu Ihrer vorhandenen Java-Fachlogik. Verweisen Sie auf die zugehörigen Backlog-Items und Akzeptanzkriterien.

1. Skizzieren Sie die für diesen Ablauf benötigten Komponenten einschließlich des Frontends. Nutzen Sie Ihr Komponentendiagramm aus Übung 5 als Ausgangspunkt. Ordnen Sie die vorhandenen Klassen zu und beschreiben Sie die Verantwortlichkeiten der Komponenten.
2. Zeichnen Sie die bereitgestellten und benötigten Schnittstellen ein. Definieren Sie für mindestens eine fachliche Schnittstelle die Operation(en), Parameter, Rückgabewerte und das Verhalten bei Fehlern. Legen Sie außerdem fest, welche Daten das Frontend an das Backend übergibt und welche Antwort es erhält.
3. Legen Sie für einen Hauptablauf und einen Alternativ- oder Fehlerfall die Ausgangslage, Eingaben und erwarteten Ergebnisse fest.

Begründen Sie eine Komponentengrenze anhand der Entwurfsprinzipien aus der Vorlesung (z. B. Kohäsion, lose Kopplung oder Trennung der Belange). Sichern Sie Ihre Skizze, den Schnittstellenvertrag und die Testfälle vor der KI-Implementierung in einem eigenen Commit. Bewahren Sie das ursprüngliche Modell aus Übung 5 auf.

## Aufgabe 2 – Komponenten implementieren und testen (mit KI)

Verwenden Sie Ihre vorhandenen Java-Klassen und bilden Sie daraus eine oder mehrere fachliche Komponenten. Mindestens eine fachliche Schnittstelle soll durch ein Java-`interface` mit einer konkreten Implementierung realisiert und von einem Aufrufer genutzt werden. Verwenden Sie vorhandene Interfaces, sofern sie passen. Vermeiden Sie zusätzliche Komponenten oder Abstraktionen ohne erkennbaren Nutzen. Eine weitere Komponente und ein Test-Double sind optional.

Starten Sie Copilot im IDE-Terminal (`copilot`). Ersetzen Sie die Platzhalter durch Ihre Angaben und wählen Sie die relevanten Dateien mit `@` und Tab aus.

```text
Implementiere unseren R1-Ausschnitt [Item-IDs und Ablauf] anhand von [@eigener Entwurf und Schnittstellenvertrag] und [@relevante Anforderungen].
Verwende den vorhandenen Java-Code unter src/. Realisiere und nutze die vereinbarte fachliche Schnittstelle als Java-Interface. Halte die Fachlogik von der Benutzeroberfläche getrennt.
Ergänze in Main.java Tests über die Schnittstelle für [unsere beiden Testfälle]. Erhalte die bisherigen Tests. Verwende die Java-Standardbibliothek und ändere keine fachlichen Regeln ohne Rücksprache.
Ändere nur src/. Kompiliere und führe die Tests aus. Nenne Änderungen und tatsächliche Testergebnisse.
```

Starten Sie `Main.java` selbst. Prüfen Sie beide Fälle anhand Ihrer Erwartungen, noch ohne Browser. Bei mehreren beteiligten Komponenten prüfen Sie auch deren Zusammenarbeit. Korrigieren Sie Fehler und wiederholen Sie die betroffenen Tests. Sichern Sie den geprüften Java-Stand in einem Commit.

## Aufgabe 3 – Frontend und Komponenten integrieren (mit KI)

Verbinden Sie die ausgewählte Interaktion Ihres HTML-Klick-Prototypen mit den getesteten Komponenten. Verwenden Sie die [lokale Java-HTTP-Integrationshilfe](technik/uebung-08/README.md). Übernehmen Sie den Serverbaustein gezielt nach `src/` und ergänzen Sie Ihre eigene `ServerMain.java`. Der Browser kommuniziert über eine HTTP-API mit dem Java-Backend. Die HTTP-Anbindung ruft die fachliche Java-Schnittstelle auf; die fachlichen Regeln verbleiben in Java.

```text
Verbinde unseren Ablauf [Ablauf] in prototype/ über die HTTP-API mit unserer getesteten Java-Schnittstelle [Name]. Nutze [@Schnittstellenvertrag], @kurs/technik/uebung-08/README.md und @kurs/technik/uebung-08/SWE1LocalHttpServer.java.
Ersetze nur die entsprechenden simulierten Interaktionen durch echte Aufrufe. Zeige die tatsächlichen Ergebnisse und Fehler im Frontend an. Erhalte Oberfläche, fachliche Schnittstellen und Main.java-Tests. Keine neuen Features oder Abhängigkeiten.
Ändere nur src/ und prototype/. Kompiliere, prüfe die Schnittstelle und nenne den Startweg sowie tatsächlich ausgeführte Tests.
```

Starten Sie `ServerMain.java` gemäß der [technischen Anleitung](technik/uebung-08/README.md#start-und-stopp) aus dem Repository-Wurzelverzeichnis und öffnen Sie [http://127.0.0.1:8080/](http://127.0.0.1:8080/) (nicht per Doppelklick auf die HTML-Datei). Prüfen Sie selbst beide Testfälle über den Browser. Verfolgen Sie einen tatsächlichen Aufruf vom Frontend über die HTTP-API zur Java-Fachlogik und zurück, z. B. mit dem Netzwerk-Tab des Browsers und einer Konsolenausgabe in Java.

Daten im Speicher genügen für diesen Prototyp. Kennzeichnen Sie verbleibende Simulationen und noch nicht erfüllte Akzeptanzkriterien. Ein Serverfehler darf im Frontend nicht als fachlicher Erfolg erscheinen.

### Abschluss – Architektur und Umsetzung prüfen (ohne KI)

Erklären Sie sich gegenseitig:

- Welche Komponente übernimmt welche Verantwortung? Wie unterscheiden sich die HTTP-API und das Java-Interface?
- Wo erkennen Sie Client-Server- und Schichtenarchitektur in Ihrer Anwendung? Welche Schichten laufen im selben Prozess?
- Was müssten Sie ändern, wenn sich nur die Darstellung oder eine fachliche Regel ändert? Welche Abweichung vom ursprünglichen Komponentenmodell ist sinnvoll oder problematisch?

Halten Sie zwei Erkenntnisse mit Begründung fest. Technische Hilfe bei Start- und Programmfehlern ist erlaubt; Entwurf, erwartete Testergebnisse und Bewertung bleiben Ihre Eigenleistung. Das Soll-Aktivitätsdiagramm aus Übung 6 bleibt außerhalb des KI-Kontexts. Die eigene Architekturskizze und der Schnittstellenvertrag aus Aufgabe 1 sind dagegen für die Implementierung ausdrücklich als KI-Eingaben freigegeben.

## Abgabe

Sichern Sie den lauffähigen Code unter `src/` und `prototype/`. Unter `docs/08-architektur/` genügen Ihre Architekturskizze (z. B. `architekturskizze.png`) und eine kurze `integration.md` mit R1-Bezug, Schnittstellenvertrag, Startweg, den beiden Soll-/Ist-Tests (Java und Browser), zwei Erkenntnissen sowie offenen Kriterien. Verwenden Sie den [Pull-Request- und Team-Review-Ablauf](git-teamarbeit.md#übung-8--entwurf-komponentenstand-und-browserstand). Ein integrierter Ausschnitt ist noch kein abgeschlossenes R1: Prüfen Sie den Stand anhand Ihrer Akzeptanzkriterien und Definition of Done.
