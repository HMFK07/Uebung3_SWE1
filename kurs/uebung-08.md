Software Engineering 1 · Wintersemester 2026/2027

# Übungsblatt 8 – Softwarearchitektur und Schnittstellen

Prof. Dr. Sebastian Dünnebeil, Hochschule München

Sie verbinden Ihren HTML-Klick-Prototypen aus Übung 7 mit Ihrem Java-Code aus Übung 6. Am Ende läuft ein kleiner Ausschnitt aus Ihrem Release `R1` im Browser.

## Vorbereitung

1. Öffnen Sie Ihr bestehendes Team-Repository in IntelliJ. Eine Person übernimmt die Lehrvorlage, die zweite holt danach den Teamstand. Arbeiten Sie direkt auf `main`. [Git-Standardweg ab Übung 8](git-teamarbeit.md#ab-übung-8-gemeinsam-auf-main)
2. Sprechen Sie ab, wer anfängt. Bei jeder Übergabe holt die nächste Person vor der Bearbeitung den Teamstand mit `git pull --ff-only origin main`. Committen und pushen Sie selbst im normalen IDE-Terminal. [Arbeitsstand holen und übergeben](git-teamarbeit.md#arbeitsstand-holen-und-übergeben)
3. Starten Sie Ihre bisherige `Main.java` in IntelliJ und öffnen Sie `prototype/index.html` wie in Übung 7 im Browser. [Java-Start in IntelliJ](uebung-04.md#intellij-idea-standardweg)

## Aufgabe 1 – Komponenten und Schnittstellen entwerfen (ohne KI)

Wählen Sie einen kleinen Ablauf aus `R1`, für den Sie schon möglichst viel Java-Code haben. Legen Sie `docs/08-architektur/integration.md` an. Notieren Sie dort den Ablauf, die zugehörigen Backlog-Items und die Akzeptanzkriterien aus Übung 7.

1. Skizzieren Sie die beteiligten Komponenten einschließlich des Frontends. Nutzen Sie Ihr Komponentendiagramm aus Übung 5. Ordnen Sie die vorhandenen Klassen zu, zeichnen Sie angebotene und benötigte Schnittstellen ein und beschreiben Sie die Aufgaben der Komponenten. Begründen Sie eine Komponentengrenze mit einem Prinzip aus der Vorlesung. Speichern Sie die Skizze unter `docs/08-architektur/`, zum Beispiel als `architekturskizze.png`.
2. Halten Sie in `integration.md` den Schnittstellenvertrag fest. Welche Operation bietet das Java-Interface an? Welche Parameter nimmt sie an und was gibt sie bei Erfolg oder Fehler zurück? Welche Daten sendet der Browser und welche Antwort erwartet er?
3. Schreiben Sie in dieselbe Datei zwei Testfälle, einen Hauptfall und einen Fehlerfall. Notieren Sie für beide die Ausgangslage, die Eingabe und das erwartete Ergebnis.

**Commit 1 – Eigener Entwurf.** Prüfen Sie Ihre Skizze und `integration.md`. Committen Sie beide Dateien und pushen Sie zu `origin`. Erst nach Ihrem Entwurfs-Commit darf Copilot die benannten Dateien für den Codeauftrag verwenden.

## Aufgabe 2 – Java-Komponenten weiterentwickeln (Copilot erlaubt)

Nutzen Sie Ihre Klassen unter `src/`. Eine konkrete Klasse soll mindestens ein fachliches Java-`interface` implementieren. Rufen Sie die Operation in `Main.java` über eine Variable mit diesem Interface als Typ auf. Verwenden Sie ein vorhandenes Interface, wenn es passt. Eine fachliche Komponente genügt.

Starten Sie im IDE-Terminal `copilot`. Setzen Sie Ihre Angaben ein und wählen Sie die Dateien mit `@` und Tab aus.

```text
Setze [R1-Item und Ablauf] nur in src/ um. Nutze den vorhandenen Code,
[@Architekturskizze], @docs/08-architektur/integration.md und [@relevante Anforderungen].
Implementiere und nutze unser Java-Interface. Ergänze beide Tests in Main.java über dieses Interface.
Erhalte die bisherigen Tests und Fachregeln. Nutze die Standardbibliothek.
Kompiliere und teste. Melde die tatsächlich ausgeführten Prüfungen.
```

Starten Sie `Main.java` selbst in IntelliJ. Vergleichen Sie die tatsächlichen Ausgaben beider Fälle mit Ihrem Testsoll und notieren Sie die Ergebnisse in `integration.md`. Korrigieren Sie Fehler und wiederholen Sie die betroffenen Tests.

**Commit 2 – Geprüfte Java-Implementierung.** Committen Sie die Änderungen unter `src/` und Ihre Testergebnisse. Pushen Sie zu `origin`.

## Aufgabe 3 – Frontend und Java verbinden (Copilot erlaubt)

Übernehmen Sie `SWE1LocalHttpServer.java` gezielt nach `src/`. Ergänzen Sie dort `ServerMain.java`. Diese Klasse startet den Server und verbindet die HTTP-Anfragen des Browsers mit Ihrem getesteten Java-Interface. Passen Sie unter `prototype/` die gewählte Interaktion an. Die Fachlogik bleibt in Java. [Technische Anleitung mit Startschritten und Beispielen](technik/uebung-08/README.md)

Wenn Sie Copilot verwenden, geben Sie ihm diesen abgegrenzten Auftrag.

```text
Verbinde [Ablauf] im Frontend über die HTTP-API mit unserem Java-Interface [Name].
Richte dafür ServerMain.java ein.
Nutze @docs/08-architektur/integration.md und @kurs/technik/uebung-08/README.md.
Ändere nur src/ und prototype/. Zeige Erfolg und Fehler aus Java im Browser an.
Erhalte Oberfläche, Fachregeln und Main.java-Tests. Melde Startweg und ausgeführte Tests.
```

1. Starten Sie `ServerMain.java` in IntelliJ mit der Repository-Wurzel als Arbeitsverzeichnis. [Server starten und stoppen](technik/uebung-08/README.md#start-und-stopp)
2. Öffnen Sie [http://127.0.0.1:8080/](http://127.0.0.1:8080/) und prüfen Sie selbst dieselben zwei Fälle. Kontrollieren Sie, ob der Browser den Fehler wie vereinbart anzeigt. Verfolgen Sie einen Aufruf bis zur Java-Fachlogik und zurück, etwa im Netzwerk-Tab des Browsers und in der Java-Konsole.
3. Ergänzen Sie Startweg und Browser-Testergebnisse in `integration.md`. Daten im Speicher genügen. Kennzeichnen Sie verbleibende Simulationen.

## Abschluss – Architektur erklären und Ergebnisse sichern (ohne KI)

Erklären Sie sich gegenseitig, welche Komponente wofür zuständig ist und wie sich HTTP-API und Java-Interface unterscheiden. Zeigen Sie im Client-Server-Aufbau, was im Browser und welche Schichten im selben Java-Prozess laufen. Besprechen Sie, wo Sie die Oberfläche oder eine Fachregel ändern würden und wie Ihre Anwendung vom Komponentenmodell abweicht.

Notieren Sie zwei begründete Erkenntnisse in `integration.md`. Prüfen Sie Ihren Ausschnitt anhand der Akzeptanzkriterien und Ihrer Definition of Done. Halten Sie offene Kriterien fest.

**Commit 3 – Geprüfte integrierte Anwendung.** Committen Sie den geprüften Stand aus `src/`, `prototype/` und die ergänzte `integration.md`. Pushen Sie zu `origin`. Das zweite Teammitglied holt den Stand, startet `Main.java` und `ServerMain.java` und prüft die beiden Fälle in Java und im Browser selbst.

Entwurf, Testsoll und Bewertung liegen bei Ihnen. Technische Hilfe bei Start- und Programmfehlern ist erlaubt. Das Soll-Aktivitätsdiagramm aus Übung 6 bleibt außerhalb des KI-Kontexts.
