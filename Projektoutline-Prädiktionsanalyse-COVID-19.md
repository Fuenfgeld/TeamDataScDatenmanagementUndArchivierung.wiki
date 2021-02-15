## Outline Prädiktionsmodell COVID-19

### Studienarme: 
* SARS-CoV-2 positiven Patienten in Datensätzen suchen
* Einteilung in "schweren" vs. "milden" Verlauf und anschließender Vergleich (Risikofaktoranalyse)

### Primary Outcome: 
Notwendigkeit einer Intubation

### Secondary Outcome: 
Death 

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





