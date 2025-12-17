# 3 Program Flow & Executions

* Main execution flow with sequence diagrams
* Key user journeys or use cases
* Request/response cycles
* State management
* Error handling strategy
* Lifecycle of important objects/processes

## 3.1 Flowchart
<img width="100%" alt="drawio_HRI" src="https://github.com/user-attachments/assets/3331fd66-947f-46a8-b251-da18b10e0416" />

Das Flowchart bildet den gesamten Ablauf des interaktiven Storytelling-Systems ab. Es zeigt die fünf zentralen Zustände, sowie die Übergänge, der `State Machine`: Startup, `IDLE`, `INTRO`, `TOPIC_SELECTION`, `STORYTELLING` und `OUTRO`. Der Prozess beginnt mit der Initialisierung sämtlicher Systemkomponenten und führt anschließend über eine ereignisgesteuerte Logik durch die Interaktion mit dem Nutzer. Das Diagramm verdeutlicht, wie Gesichtserkennung, Audioausgabe, Sprachverarbeitung, LLM-Anfragen und Kontextverwaltung ineinandergreifen, um eine dynamische und adaptive Geschichte zu erzeugen. Nach Abschluss einer Story kehrt das System wieder in den `IDLE`-Zustand zurück und ist bereit für eine neue Interaktion.

## 3.2 Startup
Im Startup-Prozess wird zunächst die `StorytellerStateMachine` erzeugt, welche die Verwaltung aller Zustände übernimmt. Anschliessend initialisiert das System die Gemini API, startet den ROS-Node, lädt das TTS-Modell, richtet den Speech-Recognition-Proxy ein und konfiguriert die Nuitrack-Face-Tracking-Parameter. Zusätzlich wird der Story-Zähler gesetzt und der initiale Zustand auf `IDLE` gestellt. Danach beginnt eine Endlosschleife, in der die `State Machine` kontinuierlich ausgeführt wird.

## 3.3 IDLE 
Im `IDLE`-Zustand wartet das System passiv auf eine Person. Ein kontinuierlicher Face-Tracking-Loop läuft so lange, bis ein Gesicht erkannt wird. Sobald dies geschieht, stoppt das System das Tracking und wechselt in den `INTRO`-Zustand. Wird kein Gesicht erkannt, verbleibt das System dauerhaft in dieser Schleife.

## 3.4 INTRO
Der `INTRO`-Zustand dient als Begrüssungsphase. Das System startet erneut das Face-Tracking, spielt eine vor aufgezeichnete Intro-Audiodatei ab und beendet anschliessend das Tracking. Danach erfolgt der Übergang in den Zustand `TOPIC_SELECTION`, in dem die eigentliche Interaktion beginnt.

## 3.5 TOPIC_SELECTION
In der `TOPIC_SELECTION` fordert der Roboter den Nutzer auf, ein Thema für die Geschichte zu nennen. Dazu startet das System das Face-Tracking und spielt eine vor aufgezeichnete Audioanweisung ab. Anschliessend wird die Spracherkennung aktiviert und das System wartet auf eine Antwort. Wird ein Thema erkannt, wird es im Kontext gespeichert. Falls die Spracherkennung scheitert, gibt der Roboter eine Fehlermeldung aus und wiederholt den Zustand. Sobald ein gültiges Thema vorliegt, erzeugt das System eine kurze TTS-Ausgabe, in der das gewählte Thema bestätigt wird und begleitet diese mit einer passenden Emotion. Danach wird das Face-Tracking beendet und das System wechselt in den `STORYTELLING`-Zustand.

## 3.6 STORYTELLING
Der `STORYTELLING`-Zustand bildet den Kern des Systems und ist in drei Phasen unterteilt, die abhängig vom aktuellen Story-Zähler durchlaufen werden. In der ersten Phase, die nur beim Start der Geschichte ausgeführt wird, erzeugt das LLM auf Basis des gewählten Themas eine erste Struktur aus Story-Abschnitten und Auswahlmöglichkeiten. Während das System eine kurze Wartebotschaft abspielt, werden die Inhalte in den Kontext übernommen und alle benötigten Audiodateien generiert. Die Story-Abschnitte werden anschliessend mit passenden Emotionen und Gesten präsentiert. Danach hört das System auf die Nutzerwahl; falls keine eindeutige Antwort erkannt wird, wird eine zufällige Option gewählt. Der Story-Zähler wird erhöht und das System kehrt in den `STORYTELLING`-Zustand zurück.

In der fortlaufenden Phase wird derselbe Ablauf wiederholt, jedoch unter Einbezug der bisherigen Story-Historie. Das LLM erhält also den gesamten bisherigen Kontext, um eine konsistente Fortsetzung zu erzeugen. Auch hier werden die neuen Story-Abschnitte präsentiert, die Nutzerwahl abgefragt und der Story-Zähler erhöht, bevor das System erneut in den `STORYTELLING`-Zustand zurückkehrt.

Sobald der Story-Zähler den definierten Maximalwert erreicht, beginnt die finale Phase. Das LLM erzeugt einen abschliessenden Story-Abschnitt ohne weitere Auswahlmöglichkeiten. Die finalen Inhalte werden wie zuvor verarbeitet, mit Emotionen und Gesten präsentiert und anschliessend wird das Face-Tracking beendet. Danach wechselt das System in den `OUTRO`-Zustand.

## 3.7 OUTRO
Im `OUTRO`-Zustand verabschiedet sich das System von dem Nutzer. Dazu startet es das Face-Tracking, spielt eine vor aufgezeichnete Outro-Audiodatei ab und beendet das Tracking wieder. Anschliessend kehrt das System wieder in den `IDLE`-Zustand zurück. Damit beginnt der gesamte Ablauf erneut und das System ist bereit für eine weitere Geschichte.