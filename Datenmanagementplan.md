## 1. Administrative Details

| Titel | Beschreibung  |
| ------------- | ------------- |
| Projektname  | PREDICT-COVID-19 |
| Projekttitel | Prädiktion des Krankheitsverlaufes bei COVID-19 |
| Projektbeschreibung und Datensatzbeschreibung | Die Erkrankungsschwere bei COVID-19 ist schwierig vorherzusagen. Eine prädiktives Modell basierend auf synthetischen Patientendaten soll helfen, den wahrscheinlichen Erkrankungsverlauf aufgrund verschiedener Parameter vorherzusagen und so frühzeitig eine geeignete Therapie einzuleiten. Dies kann die COVID-19 Morbidität und Mortalität potentiell signifikant reduzieren. Außerdem kann es dazu dienen, die Priorität bei Vakzinierungen festzulegen. |
| Projektlaufzeit (Beginn/Ende) | 04-01-2021 - 15-02-2021 |
| Forschungsförderer und –Programm bzw. Eigenfinanzierung  | Projekt wird im Rahmen des BIDS erstellt|
| Projektleiter ICON | Andreas Bucher, Abel Hodelin Hernandez, Oliver Hoelsken  |
| Studienleiter (PI) | Andreas Bucher, Abel Hodelin Hernandez, Oliver Hoelsken |
| Geplantes Publikationsdatum / Zeitraum der Datenpublikation | Publikation des Konzeptes auf GitHub geplant. Es ist bereits ein noch unpubliziertes Dataverse erstellt worden auf https://dataverse.org/ |
| Datum der Erstellung | 17-01-2021
| Letzte Änderung DMP |  12-02-2021
| Version | 1 | 

## 2. Verantwortlichkeiten (Kontaktdaten)
| Name | Rolle | Kontaktdaten | ORCID |
| ------------- | ------------- | ------- |---|
| Abel Hodelin Hernandez | Forscher  | abel.hodelin-hernandez@master-bids.de | https://orcid.org/0000-0002-4295-9899 |
 | Andreas Bucher | Forscher  | andreas.bucher@master-bids.de | https://orcid.org/0000-0001-9194-5955 |
| Oliver Hölsken | Forscher | oliver.hoelsken@master-bids.de | https://orcid.org/0000-0001-6086-9275  |


## 3. Datenmanagement
Die Prozesse des Datenmanagements folgen den **FAIR-Kriterien**: 
|Kriterium| Beschreibung|
|----|-----|
| **Findable** | Die Versionsverwaltung von GitHub unseres Projekts [Prädiktion des Krankheitsverlaufes bei COVID-19](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung) ermöglich die Zuordnung der Daten. Gleichseitig beschreibt die Dokumentation mittels Wiki die Daten und Metadaten. Das Auffinden solcher Information ist durch das Wiki zusammen mit Quellcode und Schemata unterstützt. |
| **Accessible** | Sowohl Google Drive als auch GitHub nutzen ein https Protokoll somit sind die Daten sicher aufbewahren. 
| **Interoperable** | Die Plattform dieses Projekts ist Google Colaboratory kurz "Colab" |
| **Re-Usable**| Das Skript für Erstellung und Initialisierung der Data Warehouse und das Skript für die Datenanalysen wurden in derselben Umgebung realisiert. |

### 3.1. Datenerhebung

| Inhalt | Beschreibung  |
| ----- | --- |
| Beschreibung der zu erhebenden Forschungsdaten | Eine Sekundäranalyse erfolgt auf existierenden Datenbeständen. Diese wurden mittels Synthea erstellt (https://github.com/synthetichealth/synthea/wiki) |
|Beschreibung der ETL-Strecke und Erstellung des Data Warehouse| https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/wiki/ETL-Dokumentation|
|Beschreibung des Data Warehouse |https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/wiki/Data-Warehouse-Beschreibung|

Charakteristika des ursprünglichen Datensatzes

|Patienten|Menge|
|-|-|
| Patienten in der Studie | 1185|   
| Getestet auf COVID-19 | 995|      
| Positiver Test auf COVID-19 | 951|
| Kontrollgruppe (Mild COVID-19) |928|
| Stidiengruppe (Severe COVID-19) |23|


### 3.2. Datenspeicherung- und Datenzugriff
* Speicherung: Filehosting-Dienst des Unternehmens Google LLC Google Drive 
* Datensicherheit: Sicherheit des Anbieters (Google LLC)
* Back-Up: Lokale Kopie der rohen Daten im Rechner der Forscher dieses Projekts. Außerdem zentrale Speicherung in der Cloud der Charité - Universitätsmedizin Berlin. 

- Wer hat wann Zugang zu den Daten
  - Abel Hodelin Hernandez
  - Oliver Hoelsken
  - Andreas Bucher

### 3.3. Um die FAIR-Kriterien einzuhalten sind die Daten und Dokumentation des Projekts im GitHub-Repositorium organisiert. 
  - Rohdaten (Google Drive): alle Studierende des Masterstudiengangs _Biomedizinische Informatik und Data Science (M.Sc.)_ mit eine Google Konto des Studiengangs
  - Verarbeitete Daten und Quellcode (Google Drive): Forscher des Projekts 
     - Abel Hodelin Hernandez
     - Oliver Hoelsken
     - Andreas Bucher
  - Metadaten und Dokumentation (GitHub): Alle mit Internetzugang (Public Repositorium).
  
Um dieses Analysis durchzuführen benötigt man eine Google Konto und die weitere [System Umgebung](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/wiki/System-Umgebung)

Die benutzte Plattform dieses Projekts ist Google Colaboratory kurz "Colab". Diese interaktive Umgebung, die als Colab-Notebook bezeichnet wird, ermöglicht das Schreiben, Ausführen und Dokumentation von Python-Skripten. Dank der Arbeit mit Python benötigt man keine extra Umgebung für die Arbeit mit Datenbanken/SQL, da eine eingebaute SQLite Umgebung implementiert ist, sodass keiner externe Server für das Data Warehouse benötigt wird. Die verwendeten Codes in dem Data Warehouse sind in [Data Warehouse Beschreibung](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/wiki/Data-Warehouse-Beschreibung) dokumentiert.
  - Python als Skript-Sprache
  - Die ursprüngliche Daten sind in comma-separated value (CSV)  Dateiformat.
  - Das Data Warehouse ist eine SQLite-Datenbank (SQL)

Das Skript für Erstellung und Initialisierung der Data Warehouse und das Skript für die Datenanalysen wurden in derselben Umgebung realisiert. Alle Schritten und Bausteine sind im [Wiki](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/wiki) dokumentiert, um die Nutzung für die Öffentlichkeit zu unterstützen.
  - ETL Strecke: 
    - [Dokumentation](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/wiki/ETL-Dokumentation)
    - [Implementierung / Dokumentation](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/COVID19_Allergy_ETL.ipynb)
  - Data Warehouse: 
     - [Dokumentation](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/wiki/Data-Warehouse-Beschreibung)
  - Daten Analyse
    - [Implementierung / Dokumentation](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/PREDICT_COVID_19_EDA.ipynb)

### 3.4. Datendokumentation und Metadaten erstellen 
Die Vergabe eines DOIs als persistenter Identifier entsteht während der Veröffentlichung des Repositoriums. Der Datensatz wird nach Dublin Core annotiert für eine Veröffentlichung. Hierfür ist bereits ein dataverse auf der Plattform Dataverse erstellt worden (s. Tabelle).

GitHub Repositorium "[PREDICT-COVID19](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung)"
| Quellsystem | Beschreibung |  Titel | Dateityp | Datum | Version | Link
| ----- | --- | --- | ---| --- | --- | --- | 
| GitHub | Bild der Datenbank Schema | projekt_covid_allergy.png | .png |29.01.2021 || [[1]](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/projekt_covid_allergy.png)
| Colab-Book | Erstellung der ETL Strecke, Data Lake und Data Warehouse| COVID19_Allergy_ETL.ipynb | .ipynb |29.01.2021 ||[[2]](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/COVID19_Allergy_ETL.ipynb) |
| SQL Statement | Schema der Datenbank [SQL Statement (SQLite)] | covid19_allergy_schema.sql | .sql |29.01.2021 || [[3]](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/covid19_allergy_schema.sql) |
| GitHub | CSV Wiki | CSV Dateien für die Erstellung der Datenbank | .git | || [[4]](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/wiki/CSV-Dateien-f%C3%BCr-die-Erstellung-der-Datenbank)
| Colab-Book | Erstellung der Exploratoriven Datenanalyse | PREDICT COVID-19_EDA | .ipynb | 10.02.2021 || [[5]](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/PREDICT_COVID_19_EDA.ipynb)
| Harvard Dataverse | Archivierung und Metadaten | PREDICT COVID19 | | 11.02.2021 || [[6]](https://dataverse.harvard.edu/dataverse/PRECOV)
| Harvard Dataverse | Dataset (DRAFT), unpublished  | cov_alle.db (doi:10.7910/DVN/ZHM8AQ) | .db | 11.02.2021 | | [[7]](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/ZHM8AQ&version=DRAFT) 

Die Metadaten wurden für die Datenbank nach Dublin Core Initiative formatiert
http://dublincore.org/

`<dc:title>cov_alle.db</dc:title>
<dc:creator>Team Data Sc</dc:creator>
<dc:subject>Synthetic Patient Population Simulator</dc:subject>
<dc:description>Database for the Team Data Sc in the Biomedical Informatics and Data Science (M.Sc.) online master program.</dc:description>
<dc:publisher>Team Data Sc</dc:publisher>
<dc:date>12.02.2021</dc:date>
<dc:type>Database</dc:type>
<dc:format>.db</dc:format>
<dc:source>Synthetic Dataset</dc:source>
<dc:rights>MIT License</dc:rights>`



### 3.5. Data Sharing 
Ist nicht vorgesehen. 

### 3.6. System Umgebung
[System Umgebung](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/wiki/System-Umgebung)

### 3.7. Archivierung
Eine Beschreibung erfolgt im [Archivierungskonzept](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/wiki/Archivierungskonzept)