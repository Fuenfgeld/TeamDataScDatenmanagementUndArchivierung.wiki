![Projektouline](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/PREDICT-COVID-19_Projekt%20outline.png)

## PREDICT COVID-19 
Es handelt sich um eine Analyse synthetischer Patientendaten mit einer nachgewiesenen COVID-19 Infektion. Es werden komplexe Datamanagement-Tools angewendet, um ein Data-Warehouse ausgehend von ungeordneten csv. Dateien zu erstellen und anschließend für die Datenanalyse zu nutzen.

### Studienarme: 
* SARS-CoV-2 positiven Patienten in Datensätzen suchen
* Einteilung in "schweren" vs. "milden" Verlauf und anschließender Vergleich (Risikofaktoranalyse)

### Primary Outcome: 
Risikofaktoranalyse

### Selektionsparameter
COVID-19 Patienten suchen als Studiengruppe (SARS-RNA detected)
Krankenhaus-Patienten mit negativem Ergebnis als Referenz (SARS-RNA not detected) aus den csv. files _Allergy_ und _COVID-19_
(jeweils aus Observation Tabelle)

Verlauf der Krankheit (schwer / mild)
- Schwerer Verlauf der Krankheit
  - Intubierte Patienten (Tubus vorhanden) 

- Milder Verlauf der Krankheit
  - Nicht intubierte Patienten 

### Studienparameter Laborwerte: 
Attribute mit Laborparametern aus den Allergiepatienten zur Referenz wo vorhanden.
- Neutrophilen/Lymphozyten Verhältnis und Outcome/Erkrankungsschwere
- SOFA Scores (Intensivmedizin)
- Sauerstoffsättigung

### Studienparameter Vorerkrankungen:
Vergleich Vorerkrankungen (aus Conditions) 

### Vergleich demographische Daten (aus Patients)
- Age
- Ethnicity
- Stadt

Abbildung
![Projektouline](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/Projektoutline.png)





