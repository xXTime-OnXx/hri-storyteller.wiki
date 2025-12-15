# 2 Architecture

## 2.1 Logical
* Component breakdown and responsibilities
* Layer architecture (e.g., presentation, business logic, data access)
* Module dependencies and interactions
* Design patterns applied (MVC, Repository, Factory, etc.)
* Separation of concerns explanation

## 2.2 Physisch
Unsere Anwendung folgt einer zentralisierten ROS-Knoten-Architektur, die durch Cloud-Ressourcen erweitert wird. Wir unterscheiden dabei zwischen der lokalen Verarbeitung auf dem Roboter (für Latenz-kritische Aufgaben und Datenschutz) und der externen Verarbeitung (für rechenintensive KI).

### Hardware-Topologie

Die physische Verteilung der Aufgaben gliedert sich in zwei Hauptkomponenten:

1. **QTRobot PC:** Dies ist das Herzstück unserer physischen Architektur, in dem Fall der Container, den wir benutzen konnten. Hier läuft der ROS-Master und unser primärer Applikations-Knoten. Dieser hostet die `StorytellerStateMachine`, die Zustandsverwaltung, die lokale TTS-Generierung (Coqui) und das Head-Tracking. Er nutzt CPU und RAM intensiv für die Audio-Synthese und Bildverarbeitung.

2. **QTRobot Peripherie & Controller:** Die Sensoren und Aktoren des QTRobots.
* Kamera & Nuitrack: Die Middleware Nuitrack läuft als Hintergrunddienst und liefert vorverarbeitete Skelett-Daten an unseren Knoten.
* Mikrofon & Audio: Unser `InputService` greift über ROS-Services auf die Audio-Hardware zu.
* Motoren: Der `RobotService` und `FaceTrackerService` sendet Befehle an die Motor-Controller (Head/Arms).