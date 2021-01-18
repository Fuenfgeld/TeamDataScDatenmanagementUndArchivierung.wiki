## 1. Administrative Details

|   |  |
| ------------- | ------------- |
| Projekt ID | XX  |
| Projektname  | PREDICT-COVID-19 |
| Projektitel | Prädiktion des Krankheitsverlaufes bei COVID-19 |
| Projektbeschreibung und Datensatzbeschreibung | Die Erkrankungsschwere bei COVID-19 ist schwierig vorherzusagen. Eine prädiktives Modell basierend auf synthetischen Patientendaten soll helfen, den wahrscheinlichen Erkrankungsverlauf aufgrund verschiedener Parameter vorherzusagen und so frühzeitig eine geeignete Therapie einzuleiten. Dies kann die COVID-19 Morbidität und Mortalität potentiell signifikant reduzieren. |
| Projektlaufzeit (Beginn/Ende) | 04-01-2021 - 12-02-2021 |
| Forschungsförderer und –programm bzw. Eigenfinanzierung  | Projekt wird im Rahmen des BIDS erstellt|
| Projektleiter ICON | Andreas Bucher, Abel Hodelin-Hernandez, Oliver Hoelsken |
| Studienleiter (PI) | Andreas Bucher, Abel Hodelin-Hernandez, Oliver Hoelsken |
| Zuständige Ethikkommission | NA |
| Relevante Policies | NA |
| Geplantes Publikationsdatum / Zeitraum der Datenpublikation | Publikation des Konzeptes auf GitHub geplant |
| Geplante Kosten (falls Kosten nicht durch Dritte getragen werden, z.B. für Datenmanagement (FAIRe Daten), Archivierung) ||
| Datum der Erstellung/Änderung DMP, Version  | 17-01-2021, Version 1.0 |

## 2. Verantwortlichkeiten (Kontaktdaten)
| Rolle | Name / Kontakdaten | Kommentar |
| ------------- | ------------- | ------- |
| Forscher  | Abel Hodelin-Hernandez, Andreas Bucher, Oliver Hölsken |    |
| DIZ, optional  | Organisation des Datenmanagements und der sicheren Speicherung und Langzeitarchivierung der generierten digitalen Forschungsdaten   | |
| Externe Partner | ||

## 3. Datenmanagement
### 3.1. Datenerhebung
|  |  |
| ----- | --- |
| Beschreibung der zu erhebenden Forschungsdaten | Eine Sekundäranalyse erfolgt auf existierenden Datenbeständen. Diese wurden mittels Synthea erstellt (https://github.com/synthetichealth/synthea.wiki.git) |
### 3.2. Datenspeicherung- und Datenzugriff
* Wo bewahrst du die Daten auf? 
* Datensicherheit? 
* Back-Up 

* Wer hat wann Zugang zu den Daten 

* FAIR Kriterien 
* Findable 
* Accessible 
* Interoperable – Format abgespeichert, die jede andere Software benutzen kann 
* Re-Usable 

### 3.3. Datendokumentation und Metadaten erstellen 
GitHub Repositorium "[PREDICT-COVID19](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung)"
| Quellsystem | Beschreibung |  Titel | Dateityp | Datum | Version | Link
| ----- | --- | --- | ---| --- | --- | --- | 
| GitHub | Datenbankbeschreibung | projekt_covid_allergy.png | .png | || [[1]](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/projekt_covid_allergy.png)
| Jupyter-Notebook | Quellcode  | ProjektCovid19Allergy.ipynb | .ipynb | ||[[2]](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/ProjektCovid19Allergy.ipynb) |
| SQL Statement | Erstellung der Datenbank | covid19_allergy_schema.sql | .sql | || [[3]](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/covid19_allergy_schema.sql) |
| SQL Statement (SQLite) | Export von Select-Statement in CSV-Dateien für Analyse | export_to_csv.sql | .sql | 18.01.2021 || [[4]](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/export_to_csv.sql) |
| GitHub | CSV Wiki | CSV Dateien für die Erstellung der Datenbank | .git | || [[5]](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/wiki/CSV-Dateien-f%C3%BCr-die-Erstellung-der-Datenbank)

### 3.4. Data Sharing 