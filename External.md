# Externe Lösungen und Algorithmen

Um die Funktionalität unseres interaktiven Storytellings zu gewährleisten, greifen wir auf eine Kombination aus Cloud-Services (für rechenintensive Intelligenz) und lokalen Bibliotheken (für geringe Latenz und Datenschutz) zurück.

## 3.1 Story & Logik: Google Gemini API (Cloud Service)
Für die dynamische Generierung der Geschichte nutzen wir das Large Language Model (LLM) von Google.

* **Service:** Google Gemini API
* **Modell:** `gemini-2.5-flash-lite`
* **Verwendung:** Dieser Service fungiert als das "kreative Gehirn" des Roboters. Wir senden hier immer die gesamte Story und die getroffenen Entscheidungen des Users mit.
* **Technische Integration:**
    * Die Kommunikation erfolgt über eine **REST-Schnittstelle** (`requests`-Library).
    * Der Output wird als **JSON-Objekt** angefordert und geparst, um den reinen Text von den Emotionen und Gesten zu trennen.

## 3.2 Sprachsynthese: Coqui TTS & FFmpeg
Um dem Roboter eine angenehme, nicht-robotische Erzählstimme zu verleihen, benutzen wir ein TTS-Modell, welches lokal ausgeführt wird.

* **Bibliothek:** Coqui TTS (`TTS`-Python-Paket)
* **Modell:** `tts_models/en/vctk/vits`
* **Verwendung:** Umwandlung der generierten Text-Antworten in Audio-Dateien (`.wav`).
* **Technische Integration:**
    * Als Sprecher-ID wurde **`p230`** (männliche Stimme) gewählt, da diese eine angenehme Tiefe für das Storytelling besitzt.
    * **Audio-Post-Processing (FFmpeg):** Die generierten Audio-Dateien werden direkt im Anschluss durch `FFmpeg` (via `subprocess`) bearbeitet. Dabei reduzieren wir die Geschwindigkeit (`atempo=0.85`) und erhöhen die Lautstärke (`volume=5dB`), um eine ruhigere, verständlichere Erzählweise zu erreichen.

## 3.3 Wahrnehmung: Nuitrack Middleware (Lokale Middleware)
Für die visuelle Interaktion greifen wir auf die im QTRobot integrierte Middleware zurück.

* **Software:** Nuitrack SDK
* **Verwendung:** Erkennung des Benutzers und dessen Emotionen.
* **Funktion:** Nuitrack liefert uns die **Skelett-Daten** und **Gesichtsparameter**. Diese Rohdaten nutzen wir im `FaceTrackerService`, um festzustellen, ob eine Person anwesend ist und diese dann zu tracken.