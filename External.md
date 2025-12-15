# Externe Lösungen und Algorithmen

Um die Funktionalität unseres interaktiven Storytellings zu gewährleisten, greifen wir auf eine Kombination aus Cloud-Services (für rechenintensive Intelligenz) und lokalen Bibliotheken (für geringe Latenz und Datenschutz) zurück.

## Story & Logik: Google Gemini API (Cloud Service)
Für die dynamische Generierung der Geschichte nutzen wir das Large Language Model (LLM) von Google.

* **Service:** Google Gemini API
* **Modell:** `gemini-2.5-flash-lite`
* **Verwendung:** Dieser Service fungiert als das "kreative Gehirn" des Roboters. Wir senden hier immer die gesamte Story und die getroffenen Entscheidungen des Users mit.
* **Technische Integration:**
    * Die Kommunikation erfolgt über eine **REST-Schnittstelle** (`requests`-Library).
    * Der Output wird als **JSON-Objekt** angefordert und geparst, um den reinen Text von den Emotionen und Gesten zu trennen.

## Sprachsynthese: Coqui TTS & FFmpeg
Um dem Roboter eine angenehme, nicht-robotische Erzählstimme zu verleihen, benutzen wir ein TTS-Modell, welches lokal ausgeführt wird.

* **Bibliothek:** Coqui TTS (`TTS`-Python-Paket)
* **Modell:** `tts_models/en/vctk/vits`
* **Verwendung:** Umwandlung der generierten Text-Antworten in Audio-Dateien (`.wav`).
* **Technische Integration:**
    * Als Sprecher-ID wurde **`p230`** (männliche Stimme) gewählt, da diese eine angenehme Tiefe für das Storytelling besitzt.
    * **Audio-Post-Processing (FFmpeg):** Die generierten Audio-Dateien werden direkt im Anschluss durch `FFmpeg` (via `subprocess`) bearbeitet. Dabei reduzieren wir die Geschwindigkeit (`atempo=0.85`) und erhöhen die Lautstärke (`volume=5dB`), um eine ruhigere, verständlichere Erzählweise zu erreichen.

## Wahrnehmung: Nuitrack Middleware (Lokale Middleware)
Für die visuelle Interaktion greifen wir auf die im QTRobot integrierte Middleware zurück.

* **Software:** Nuitrack SDK
* **Verwendung:** Erkennung des Benutzers und dessen Emotionen.
* **Funktion:** Nuitrack liefert uns die **Skelett-Daten** und **Gesichtsparameter**. Diese Rohdaten nutzen wir im `FaceTrackerService`, um festzustellen, ob eine Person anwesend ist und diese dann zu tracken.

## Algorithmen
Unser Hauptprogramm ist ein einzelner ROS-Knoten, der in einer Endlosschleife (`while True`) eine **Finite State Machine (FSM)** ausführt.

#### A. Die State Machine (Logischer Ablauf)
Die Klasse `StorytellerStateMachine` koordiniert den physischen Ablauf. Sie hält den `StoryContext` (die bisherige Geschichte) und delegiert die Ausführung an spezialisierte Handler (`Intro`, `Storytelling`, `Outro`).

#### B. Algorithmus: Face-Tracking
Damit der Roboter den Zuhörer während der Interaktion natürlich ansieht, implementieren wir einen eigenen Regelkreis im `FaceTrackerService`.
* **Funktionsweise:**
    1.  Empfang der `Faces`-Nachricht von Nuitrack.
    2.  Berechnung des Mittelpunkts zwischen den Augen (`eye_mid`).
    3.  Berechnung des Fehlers zur Bildmitte (`error = eye_mid - center`).
    4.  Berechnung der Stellgrösse für die Kopfmotoren: `command = Gain * error`.