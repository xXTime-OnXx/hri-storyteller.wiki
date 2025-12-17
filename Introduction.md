# 1 Einführung & Systemübersicht

## 1.1 Einführung
Im HRI‑Projekt "Interactive Storyteller" haben wir mithilfe des QTrobot ein System entwickelt, welches nicht nur eine Geschichte erzählt, sondern den Nutzer auch aktiv in den Erzählprozess einbindet. Das System erlaubt es Themenwünsche einzubringen und Entscheidungen über den weiteren Verlauf der Handlung zu treffen, sodass die Geschichte dynamisch an die Eingaben des Nutzers angepasst wird.

## 1.2 Ziel
Das Ziel des Projekts besteht darin, ein interaktives Erzählsystem zu entwickeln, das die technischen Möglichkeiten des QTrobot nutzt, um eine dynamische und nutzerzentrierte Geschichte zu erzeugen. Dabei soll untersucht werden, wie sich bestehende QT‑Funktionen, wie zum Beispiel Gesichtstracking oder Sprachinteraktion, sinnvoll mit einer externen LLM‑API kombinieren lassen, um eine flexible und natürlich wirkende Interaktion zu ermöglichen. Neben der technischen Umsetzung mussten dabei auch grundlegende Aspekte der Mensch‑Roboter‑Interaktion berücksichtigt werden. Dazu gehören unter anderem Überlegungen zum Roboterdesign (z. B. Individualisierung und verständliche Affordances), zur verbale und non‑verbalen Kommunikation, zur räumlichen Interaktion sowie zur Sicherheit im Umgang mit dem Roboter.

## 1.3 Systemübersicht

<img width="180" height="370" alt="high_level" src="https://github.com/user-attachments/assets/38b0cdfc-499f-465e-a47f-53a6bd60ae1a" />

1. **Startup:** Initialisiert alle benötigten Module (LLM, ROS, TTS, Face‑Tracking, Speech‑Recognition) und startet die `State Machine`.
2. **IDLE:** Roboter wartet, bis ein Gesicht erkannt wird.
3. **INTRO:** Kurze Begrüßung, bevor die Interaktion beginnt.
4. **TOPIC_SELECTION:** Nutzer wählt ein Thema für die Geschichte.
5. **STORYTELLING:** Die Geschichte wird in mehreren Phasen erzählt. Das LLM liefert Story‑Abschnitte und Auswahlmöglichkeiten, der Nutzer beeinflusst den Verlauf.
6. **OUTRO:** Der Roboter beendet die Geschichte und kehrt in den `IDLE`-Zustand zurück.