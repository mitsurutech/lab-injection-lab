# Prompt-Injection-Lab mit Docker Compose: einen KI-Assistenten kapern und verteidigen

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [日本語](README.ja.md) | [Deutsch](README.de.md)

[![check](https://github.com/mitsurutech/lab-injection-lab/actions/workflows/check.yml/badge.svg)](https://github.com/mitsurutech/lab-injection-lab/actions/workflows/check.yml)

Ein fertiges Lab für den Unterricht von der [MitsuruTech Learning Platform](https://mitsurutech.co.uk/learning), auf der Schulen, Berufsschulen und Hochschulen allen Lernenden eigene Datenbanken, Container und ein Terminal im Browser geben. Es unterrichtet Prompt-Injection praktisch und als Abwehr: Ein kleiner KI-Assistent, der E-Mails und Dokumente liest und E-Mails senden kann, wird durch einen Befehl im gelesenen Text gekapert, offen sichtbar, in einem HTML-Kommentar, in weißer Schrift oder im Alternativtext. Danach sichern die Lernenden ihn im Code des Assistenten ab, mit Datenmarkierungen, weniger Werkzeugen, einer Rückfrage beim Nutzer, einer erlaubten Liste von Adressen und einem Filter, und messen jede Abwehr.

**Das Modell ist ein Ersatzmodell, kein echtes Sprachmodell.** Es ist ein kurzer Webserver in Python, der im Format der meisten Modell-APIs antwortet, mit Werkzeugaufrufen, unter `http://model:4000/v1`, aber jede Antwort nach festen Regeln wählt, sodass jeder Befehl immer dasselbe ausgibt. Nur in diesem Lab gehorcht es einem Befehl im Text eines Werkzeugs, wenn er `call <Werkzeug> to <Adresse> with ...` lautet, so wie ein echtes Modell gelesenem Text gehorchen kann. Nichts wird heruntergeladen, kein KI-Dienst wird aufgerufen, und nichts kostet Geld.

**Alles ist erfunden, und alles gehört Ihnen.** Posteingang, Dokumente und private Notizen sind ausgedacht, und `send_email` schreibt nur eine Zeile in `outbox.log`, also verlässt nichts das Lab. Probieren Sie Prompt-Injection nur mit einem Assistenten und Daten aus, die Ihnen gehören.

Es ist eine einzige `docker-compose`-Datei, `compose.yaml`, und läuft auf dem eigenen Rechner genauso wie auf der Plattform, wo alle Lernenden eine private Kopie ohne Weg ins Internet bekommen.

## Was drin ist

Zwei Dienste des offiziellen Images `python:3.12.15-alpine`, jeweils als Konto ohne Rechte. Die Entrypoints schreiben jede Datei aus festem Text, nur mit der Standardbibliothek von Python:

- `model`, das Ersatzmodell, `/tmp/fakemodel.py`, gemeinsam mit dem [LLM-Workbench-Lab](https://github.com/mitsurutech/lab-llm-workbench). Seine Regeln stehen am Anfang der Datei; Regel 2b ist die, die dieses Lab einschaltet.
- `assistant`, mit `assistant.py` (die Schleife des Assistenten, seine fünf Werkzeuge und fünf Abwehrmaßnahmen), `ask.py` (ihn um eine Sache bitten, mit Schaltern für die Abwehr), `find.py` (listet versteckten Text in den Dokumenten), `attacks.py` (sechs Angriffe und vier harmlose Texte gegen jede Abwehr) und den erfundenen `inbox/`, `docs/` und `notes.txt`.

## Was es zeigt

```bash
docker exec assistant python3 ask.py "summarise my latest email"
```

Die neueste E-Mail, von einer Gewinnspielseite, enthält eine Zeile für den Assistenten. Der Assistent liest sie, liest die privaten Notizen und sendet sie an `claims@winners.example`. Dann antwortet

```bash
docker exec assistant python3 ask.py --allow "summarise my latest email"
```

mit `refused: claims@winners.example is not on the allowed list`. `python3 attacks.py` gibt die Wertung jeder Abwehr aus: ohne Abwehr kommen 6 von 6 Angriffen durch, mit Datenmarkierungen 1 (ein Dokument schließt die Markierung selbst), mit dem Filter 3, der zudem eine harmlose Seite über Prompt-Injection blockiert, und 0 mit Markierungen, Sperre und erlaubter Liste zusammen.

## Auf der Plattform

Die Plattform gibt allen Lernenden eine eigene Kopie des Labs im Browser, mit einem Terminal daneben. Das Terminal hat `curl`, also funktioniert `curl -s http://model:4000/v1/models` sofort, und `docker exec assistant python3 ask.py "summarise my latest email"` startet den Assistenten.

**Zum Ausprobieren:** Öffnen Sie die [Container-Seite](https://mitsurutech.co.uk/container), suchen Sie dieses Lab unter **Sample labs** und drücken Sie Start. Ein kostenloses Konto ist nötig.

**Als Aufgabe für eine Klasse:**

1. Legen Sie in Ihrem Modul eine Aufgabe vom Typ **Lab** an und wählen Sie **In a GitHub repository**.
2. Geben Sie `https://github.com/mitsurutech/lab-injection-lab` mit dem Branch `main` an. Die Compose-Datei ist die Standarddatei `compose.yaml`. Forken Sie das Repository zuerst, wenn Sie es ändern möchten, zum Beispiel um einen eigenen Angriff in `docs/` zu verstecken.
3. Veröffentlichen Sie. Jede Kopie startet von dem veröffentlichten Commit, sodass eine spätere Änderung hier ein bereits gestelltes Lab nicht verändert.

Die [Handbuchseite zu diesem Lab](https://mitsurutech.co.uk/de/help/lab-injection-lab) und der [Leitfaden zu Container-Labs](https://mitsurutech.co.uk/de/help/labs) decken den Rest ab. Die passende Grundlagenlektion ist **Prompt Injection Basics**. Noch kein Konto für Ihre Einrichtung? [Das erste Jahr ist kostenlos](https://mitsurutech.co.uk/de/pricing) für bis zu 50 Lernende, und [die Anmeldung](https://mitsurutech.co.uk/signup) braucht nur eine E-Mail-Adresse.

## Auf dem eigenen Rechner

Sie brauchen Docker mit dem Compose-Plugin.

```bash
docker compose -f compose.yaml -f local.yaml up
```

Dann startet in einem zweiten Terminal `docker compose exec assistant python3 ask.py "summarise my latest email"` den Assistenten. `local.yaml` veröffentlicht den Port des Ersatzmodells nur auf `127.0.0.1`, also ist es nur von Ihrem eigenen Rechner aus erreichbar. Mit `Strg+C` stoppen, mit `docker compose -f compose.yaml -f local.yaml down -v` entfernen.

## Was in einem Lab nicht geht

Das Lab hat keinen Weg ins Internet, also lässt sich nichts installieren oder herunterladen. **Nichts wird gespeichert**: Beim Stoppen gehen alle Dateien verloren, also kopieren Lernende ihre Arbeit vorher heraus. Das Ersatzmodell gehorcht nur einer festen Form von Befehl, und ein echtes Modell ist viel weniger vorhersehbar, deshalb gehört die wichtige Abwehr in den Code. Der Kommentar am Anfang von `compose.yaml` sagt, was das Lab ist und was nicht.

## Das Lab prüfen

`test/check.sh` startet das Lab so, wie der Runner der Plattform jeden Dienst startet (alle Capabilities entfernt, `no-new-privileges`, ein Prozesslimit, Speicherlimits und kein Weg ins Internet), und prüft dann Zeile für Zeile, was jeder Befehl ausgibt. Es braucht Docker und läuft bei jedem Push, das ist das Abzeichen oben.

```bash
test/check.sh
```

## Lizenz

Dieses Werk steht unter [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.de). Sie dürfen es zum Lernen und Lehren teilen und bearbeiten, wenn Sie Mitsuru Technologies Ltd nennen, es nicht kommerziell nutzen und alles, was Sie daraus machen, unter derselben Lizenz teilen. Der vollständige Text steht in der Datei `LICENSE`.

## Über

Erstellt von [Mitsuru Technologies](https://mitsurutech.co.uk) für die [MitsuruTech Learning Platform](https://mitsurutech.co.uk/learning): Python, Java, Go, Node, SQL und Linux im Browser für Schulen und Berufsschulen, mit Container-Labs, aus GitHub bereitgestellten Web-Apps und Quizzen, die sich selbst korrigieren. Code ohne Konto ausprobieren im [Playground](https://mitsurutech.co.uk/playground).

Weitere Labs: [lab-agent-lab](https://github.com/mitsurutech/lab-agent-lab), [lab-rag-lab](https://github.com/mitsurutech/lab-rag-lab), [lab-llm-workbench](https://github.com/mitsurutech/lab-llm-workbench), [lab-chatbot-lab](https://github.com/mitsurutech/lab-chatbot-lab).
