# 2 Architektur
Dieses Kapitel beschreibt zunächst die logische Struktur mit ihren Komponenten, Mustern und Interaktionen, anschliessend die physische Verteilung auf Hardware-Komponenten und Netzwerk-Topologie.

## 2.1 Logisch
Unsere Storytelling-Anwendung folgt einer zustandsbasierten Architektur mit klarer Trennung von Geschäftslogik und technischen Services. Das System orchestriert KI-generierte Geschichten, Roboter-Interaktionen und Benutzereingaben über eine zentrale State Machine.

### 2.1.1 Komponenten-Übersicht

Die Architektur gliedert sich in drei Hauptschichten:

**1. Core-Schicht (Geschäftslogik):**
* **StorytellerStateMachine:** Zentrale Orchestrierung der Anwendung. Verwaltet fünf Zustände (IDLE, INTRO, TOPIC_SELECTION, STORYTELLING, OUTRO) und delegiert die Ausführung an spezialisierte Handler.
* **State Handlers:** Fünf Handler implementieren zustandsspezifisches Verhalten. Der `StorytellingHandler` ist das Herzstück und koordiniert Story-Generierung, parallele Audio-Verarbeitung und Face-Tracking.
* **StoryContext:** Shared Memory für Topic, Story-Historie und Benutzer-Entscheidungen. Wird zwischen allen Handlers geteilt.

**2. Service-Schicht (Technische Abstraktion):**
* **LLMService:** Kommunikation mit Google Gemini API (`gemini-2.5-flash-lite`). Baut strukturierte Prompts auf und parst JSON-Antworten mit Story-Chunks, Emotionen und Auswahloptionen.
* **RobotService:** Fassade für alle Roboter-Funktionen. Implementiert lokale TTS-Generierung (Coqui TTS, Modell vctk/vits), Audio-Nachbearbeitung (ffmpeg) und koordiniert ROS-Publisher für Emotionen/Gesten mit ROS-Services für Audio-Wiedergabe.
* **InputService:** Abstrahiert Spracheingabe über Custom ROS Service für Speech-to-Text.
* **FaceTrackerService:** P-Controller für Kopfbewegungen. Nutzt Nuitrack-Gesichtsdaten und publiziert Pan/Tilt-Befehle. Sammelt parallel Emotionsdaten während des Trackings.

**3. Infrastruktur-Schicht:**
* **PlayAudioFileServer:** Separater ROS-Node für SSH-basierten Audio-Transfer zur Roboter-Peripherie. Überbrückt Container-Umgebung und physische Hardware. Die Implementierung dieser ROS-Node wurde vom Dozenten zur Verfügung gestellt.

### 2.1.2 Architektur-Muster

**State Pattern:** Die `StorytellerStateMachine` implementiert das klassische State Pattern. Jeder Handler definiert seine eigene `handle()`-Methode und gibt den Folgezustand zurück. Dies ermöglicht klare Zustandsübergänge ohne verschachtelte Conditionals.

**Dependency Injection:** Alle Services werden zentral in der State Machine instanziiert und an Handler weitergereicht. Dies erleichtert Testing und vermeidet redundante Initialisierungen (z.B. TTS-Modell-Loading).

**Producer-Consumer:** Der `RobotService` nutzt eine Queue für parallele Audio-Generierung. Während Story-Chunks generiert werden, läuft bereits die TTS-Synthese im Hintergrund. Dies reduziert wahrnehmbare Latenz erheblich.

**Facade Pattern:** Services kapseln komplexe Subsysteme. Der `RobotService` verbirgt z.B. die Komplexität von ROS-Kommunikation, TTS-Pipeline und Audio-Nachbearbeitung hinter einfachen Methoden wie `parallel_output()`.

### 2.1.3 Modul-Interaktionen

Der typische Story-Ablauf zeigt das Zusammenspiel:

1. **Story-Generierung:** Handler erstellt Prompt → LLMService ruft Gemini API auf → JSON-Response mit story_chunks wird geparst → Chunks landen im StoryContext
2. **Parallele Verarbeitung:** Für jeden Chunk wird Audio-Generierung gestartet → WAV-Dateien werden in Queue gelegt → Handler startet Face-Tracking
3. **Ausgabe:** Audio wird aus Queue gelesen → PlayAudioFileServer transferiert via SSH → Parallel werden Emotionen/Gesten über ROS-Publisher gesendet
4. **Benutzereingabe:** InputService ruft Speech-Recognition-Service auf → Transkription wird im Context gespeichert → Nächster Chunk wird basierend auf Auswahl generiert

<div style="page-break-after: always;"></div>

### 2.1.4 Separation of Concerns

Die Architektur trennt konsequent Verantwortlichkeiten:

* **Vertikal (nach Schicht):** Core-Schicht kennt keine ROS-Details. Services kennen keine Story-Logik. Handler orchestrieren nur, implementieren aber keine technischen Details.
* **Horizontal (nach Funktion):** LLM-Prompts (`prompt.py`) sind getrennt von API-Kommunikation. Audio-Koordination ist getrennt von TTS-Generierung und Transfer.
* **Daten vs. Logik:** `StoryContext` ist reines Datenobjekt ohne Geschäftslogik. Services sind zustandslos (außer technischer Caches).

## 2.2 Physisch
Unsere Anwendung folgt einer zentralisierten ROS-Knoten-Architektur, die durch Cloud-Ressourcen erweitert wird. Wir unterscheiden dabei zwischen der lokalen Verarbeitung auf dem Roboter (für Latenz-kritische Aufgaben und Datenschutz) und der externen Verarbeitung (für rechenintensive KI).

### 2.2.1Hardware-Topologie

Die physische Verteilung der Aufgaben gliedert sich in zwei Hauptkomponenten:

1. **QTRobot PC:** Dies ist das Herzstück unserer physischen Architektur, in dem Fall der Container, den wir benutzen konnten. Hier läuft der ROS-Master und unser primärer Applikations-Knoten. Dieser hostet die `StorytellerStateMachine`, die Zustandsverwaltung, die lokale TTS-Generierung (Coqui) und das Head-Tracking. Er nutzt CPU und RAM intensiv für die Audio-Synthese und Bildverarbeitung.

2. **QTRobot Peripherie & Controller:** Die Sensoren und Aktoren des QTRobots.
* Kamera & Nuitrack: Die Middleware Nuitrack läuft als Hintergrunddienst und liefert vorverarbeitete Skelett-Daten an unseren Knoten.
* Mikrofon & Audio: Unser `InputService` greift über ROS-Services auf die Audio-Hardware zu.
* Motoren: Der `RobotService` und `FaceTrackerService` sendet Befehle an die Motor-Controller (Head/Arms).