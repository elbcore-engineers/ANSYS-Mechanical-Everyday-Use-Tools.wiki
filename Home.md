# Mechanical Buttons
> :file_folder: [Buttons hier herunterladen](https://github.com/elbcore-engineers/ANSYS-Mechanical-Everyday-Use-Tools/archive/refs/heads/main.zip)

## Was sind Button?
Ansys Mechanical bietet mit Buttons eine einfache Möglichkeit, wiederkehrende Aufgaben direkt aus der grafischen Oberfläche heraus per Python-Skripting zu **automatisieren**:
- Diese Buttons können im Menüs platziert werden und führen beim Anklicken **Python-Code** aus, der auf das Mechanical-Modell zugreift. 
- Der Anwender muss zur Verwendung über **keine Programmierkenntnisse** verfügen.
- Buttons können auch im **Read Only-Modus** ausgeführt werden, solange das Skript weder Modelländerungen noch das Erstellen von Ausgabeergebnissen beinhaltet.


<img width="300" height="200" alt="Buttons_Ueberblick_01" src="https://github.com/user-attachments/assets/dff0f3ed-2acf-476a-a4f8-b4ca227591f4" />

## Kurzübersicht

### Elbcore Standardizer <img width="30" height="30" alt="elbcore_standardizer" src="https://github.com/user-attachments/assets/e5dc5c86-0409-4266-af8e-0589873b214f" />
- **Aktuelle Version**: "elbcore_standardizer_v-03".
- **Beschreibung**: Automatisiert Grundeinstellungen, die vor oder nach jeder FE-Simulation standardmäßig getätigt werden.
- **Vollständig einsetzbar**: Static Structural, Transient Structural.
- **Eingeschränkt einsetzbar** (nur Post Processing Mode): Harmonic Response.

### Reaction Generator <img width="30" height="30" alt="image_reaction_generator" src="https://github.com/user-attachments/assets/82298cfb-311d-497c-8b9b-8911727601c1" />
- **Aktuelle Version:** "reaction_generator_v0-3"
- **Beschreibung:** Legt automatisiert Ergebnisse für alle Randbedingungen, Kontakte, Balken und Joints an und gruppiert diese nach Typen.
- **Vollständig einsetzbar:** Static Structural, Transient Structural, Harmonic Response.

### Reaction Exporter <img width="30" height="30" alt="image_reaction_exporter" src="https://github.com/user-attachments/assets/7b6ef56a-bfb2-45f3-b6dc-5498e03497cf" />
- **Aktuelle Version:** "reaction_exporter_v0-3".
- **Beschreibung:** Exportiert Kraft- und Momentenreaktionen für alle Randbedingungen, Kontakte, Balken und Joints, die als Probe angelegt sind, als gemeinsame csv-Datei.
- **Vollständig einsetzbar:** Static Structural, Transient Structural, Harmonic Response.

### True 235 Painter <img width="30" height="30" alt="true_S235_painter" src="https://github.com/user-attachments/assets/8f88ce48-f5dd-45c2-b2c4-7d3480d0a02a" />
- **Aktuelle Version:** "true_S235_painter_v0-3".
- **Beschreibung:** Erlaubt es die Farbskalar der Konturplots für eine Ergebnisgrößen schnell anzupassen (z. B. alle Mises-Spannungen auf 235 N/mm² skalieren).
- **Vollständig einsetzbar:** Alle Analyseverfahren, Solution Combination

### Pretension Setter <img width="30" height="30" alt="pretension_setter" src="https://github.com/user-attachments/assets/67aef9ed-eb3d-4820-a720-abcd1acfaa07" />
- **Aktuelle Version:** "pretension_setter_v0-3".
- **Beschreibung:** Erlaubt es Balkenvorspannungen schnell nach VDI zu berechnen und automatisiert aufzubringen.
- **Vollständig einsetzbar:** Static Structural, Transient Structural
- **Eingeschränkt einsetzbar** (Kennwerte einlesen): Alle Analyseverfahren

## Installation
...

## Button 1
...

## Button 2
...

## Button 3
...