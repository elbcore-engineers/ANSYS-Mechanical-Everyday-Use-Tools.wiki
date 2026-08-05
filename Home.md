# 1 Mechanical Buttons
> :file_folder: [Buttons hier herunterladen](https://github.com/elbcore-engineers/ANSYS-Mechanical-Everyday-Use-Tools/archive/refs/heads/main.zip)

## 1.1 Was sind Buttons?
Ansys Mechanical bietet mit Buttons eine einfache Möglichkeit, wiederkehrende Aufgaben direkt aus der grafischen Oberfläche heraus per Python-Skripting zu **automatisieren**:
- Diese Buttons können im Menüs platziert werden und führen beim Anklicken **Python-Code** aus, der auf das Mechanical-Modell zugreift. 
- Der Anwender muss zur Verwendung über **keine Programmierkenntnisse** verfügen.
- Buttons können auch im **Read Only-Modus** ausgeführt werden, solange das Skript weder Modelländerungen noch das Erstellen von Ausgabeergebnissen beinhaltet.
- Ein Button muss nur einmalig installiert werden.


<img width="300" height="200" alt="Buttons_Ueberblick_01" src="https://github.com/user-attachments/assets/dff0f3ed-2acf-476a-a4f8-b4ca227591f4" />

## 1.2 Kurzübersicht

### Eurocode Bolts  <img width="30" height="30" alt="eurcode_bolts_image" src="https://github.com/user-attachments/assets/df01642c-4a3b-41ab-bfc5-1c343047d68a" />
- **Aktuelle Version**: "eurcode_bolts_v0-2".
- **Beschreibung**: Tabellarische Übersicht und Export von Kräften/Momenten für Schrauben sowie Eurocode-Auslastungen.
- **Vollständig einsetzbar**: Joints/Beam-Connections in Static Structural, Transient Structural.

### Elbcore Standardizer <img width="30" height="30" alt="elbcore_standardizer" src="https://github.com/user-attachments/assets/e5dc5c86-0409-4266-af8e-0589873b214f" />
- **Aktuelle Version**: "elbcore_standardizer_v-03".
- **Beschreibung**: Automatisiert Grundeinstellungen, die vor oder nach jeder FE-Simulation standardmäßig getätigt werden.
- **Vollständig einsetzbar**: Static Structural, Transient Structural.
- **Eingeschränkt einsetzbar** (nur Post Processing Mode): Harmonic Response.

### Reaction Generator <img width="30" height="30" alt="image_reaction_generator" src="https://github.com/user-attachments/assets/82298cfb-311d-497c-8b9b-8911727601c1" />
- **Aktuelle Version:** "reaction_generator_v0-4"
- **Beschreibung:** Legt automatisiert Ergebnisse für alle Randbedingungen, Kontakte, Balken und Joints an und gruppiert diese nach Typen.
- **Vollständig einsetzbar:** Static Structural, Transient Structural, Harmonic Response.

### Reaction Exporter <img width="30" height="30" alt="image_reaction_exporter" src="https://github.com/user-attachments/assets/7b6ef56a-bfb2-45f3-b6dc-5498e03497cf" />
- **Aktuelle Version:** "reaction_exporter_v0-4".
- **Beschreibung:** Exportiert Kraft- und Momentenreaktionen für alle Randbedingungen, Kontakte, Balken und Joints, die als Probe angelegt sind, als gemeinsame csv-Datei.
- **Vollständig einsetzbar:** Static Structural, Transient Structural, Harmonic Response.

### True 235 Painter <img width="30" height="30" alt="true_S235_painter" src="https://github.com/user-attachments/assets/8f88ce48-f5dd-45c2-b2c4-7d3480d0a02a" />
- **Aktuelle Version:** "true_S235_painter_v0-3".
- **Beschreibung:** Erlaubt es die Farbskalar der Konturplots für eine Ergebnisgrößen schnell anzupassen (z. B. alle Mises-Spannungen auf 235 N/mm² skalieren).
- **Vollständig einsetzbar:** Alle Analyseverfahren, Solution Combination.

### Pretension Setter <img width="30" height="30" alt="pretension_setter" src="https://github.com/user-attachments/assets/67aef9ed-eb3d-4820-a720-abcd1acfaa07" />
- **Aktuelle Version:** "pretension_setter_v0-3".
- **Beschreibung:** Erlaubt es Balkenvorspannungen schnell nach VDI zu berechnen und automatisiert aufzubringen.
- **Vollständig einsetzbar:** Static Structural, Transient Structural.
- **Eingeschränkt einsetzbar** (Kennwerte einlesen): Alle Analyseverfahren.

---
## 1.3 Button: Elbcore Standardizer <img width="30" height="30" alt="eurcode_bolts_image" src="https://github.com/user-attachments/assets/df01642c-4a3b-41ab-bfc5-1c343047d68a" />

### Motivation
- Besonders bei Modellen mit vielen Schraubverbindungen ist es häufig schwer die Übersicht zugehalten.
- Eine interaktive, tabellarische Übersicht über die Reaktionslasten und Auslastungen ist daher goldwert.
- Dieses Tool gliedert die Kennwerte der Schraubverbindungen nach Analysen übersichtlich für alle Zeitschritte.
- Ein direkter Export als csv ist möglich.

### Verwendung
- 

---
## 1.4 Button: Elbcore Standardizer <img width="30" height="30" alt="elbcore_standardizer" src="https://github.com/user-attachments/assets/e5dc5c86-0409-4266-af8e-0589873b214f" />

### Motivation
- Viele Abläufe beim Aufbau eines FE-Modells werden standardmäßig gleich ausgeführt.
- Der Button soll diese Ablaufprozesse **verschnellern ** und **vereinheitlichen**.

### Verwendung
- Der Button wird standardmäßig im **Post Processing Mode** ausgeführt - Es werden keine Änderungen am Modell vorgenommen.
- Einstellungen können durch Switches aktiviert oder deaktiviert werden. Die Vorauswahl entspricht den normalerweise gewünschten Einstellungen.

---
## 1.5 Installation
In folgendem Abschnitt wird anhand des Elbcore Standardizer demonstriert, wie sich Buttons installieren und verwenden lassen.

### 1. Schritt: Buttons herunterladen:
- Die Buttons müssen zunächst heruntergeladen werden: :file_folder: [Buttons herunterladen](https://github.com/elbcore-engineers/ANSYS-Mechanical-Everyday-Use-Tools/archive/refs/heads/main.zip)

### 2. Schritt: Automation Tool in Mechanical öffnen:
- Mechanical öffnen.
- In Menüleiste auf _Automation/Manage_
- <img width="450" height="100" alt="Buttons_Installation_01" src="https://github.com/user-attachments/assets/f0c13443-bf7c-40ae-acca-a35241d5d44c" />


### 3. Schritt: Button importieren:
- Schaltfläche Button importieren auswählen.
- <img width="180" height="120" alt="Buttons_Installation_02" src="https://github.com/user-attachments/assets/e2bb9664-bf03-4ca9-97db-07de7c2bd17e" />
- Im Verzeichnis nach gewünschter Datei **elbcore_standardizer_v-03.py** suchen (alternativ Code aus Datei direkt in Fenster reinkopieren).
- <img width="300" height="200" alt="Buttons_Installation_03" src="https://github.com/user-attachments/assets/97555547-b7a2-4dd9-b829-ffef64f3c8ea" />


### 4. Schritt: Bild hinzufügen:
- Schaltfläche **Bild importieren** auswählen.
- <img width="300" height="150" alt="Buttons_Installation_04" src="https://github.com/user-attachments/assets/998f37fa-721a-4f60-859b-0b406671a5a4" />
- Im Verzeichnis nach gewünschter Datei **elbcore_standardizer.png** suchen.
- <img width="300" height="180" alt="Buttons_Installation_05" src="https://github.com/user-attachments/assets/a7a48292-6f75-47ce-975a-5ad3a221f1a9" />


### 5. Schritt: Button speichern:
- Schaltfläche **Button speichern** auswählen.
- <img width="300" height="150" alt="Buttons_Installation_06" src="https://github.com/user-attachments/assets/669d894e-01a3-4339-81b5-64d786e1681c" />


### 6. Schritt: Button ausführen:
- Button ausführen.
- <img width="400" height="80" alt="Buttons_Installation_07" src="https://github.com/user-attachments/assets/7342c477-27de-46d7-93da-4a8a9298383f" />


# 2 FEM-1D-Balken-Simulator
> :chart_with_downwards_trend: [1D Beam Simulator](https://fembeam1d-vlueddemann.streamlit.app/)
- Der 1D FEM Beam Simulator ist ein kleiner Browserbasierter Balkenrechner, um schnelle Abschätzungen vornehmen zu können.
- Solange keine Linienlasten aufgebracht werden, stimmen die Ergebnisse mit der analytischen Bernoulli-Balken-Gleichung überein.
<img width="600" height="280" alt="1D_FEM_Beam_Ueberblick_01" src="https://github.com/user-attachments/assets/70540b09-75ba-440c-9deb-4c40ccf37759" />