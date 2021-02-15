# CSV Dateien zur Erstellun der Datenbank

Für die Umsetzung dieses Projekts benötigt das Skript [COVID19_Allergy_ETL.ipynb](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/COVID19_Allergy_ETL.ipynb) die Information der CSV-Dateien von **COVID-19** und **Allergy** aus dem Data Set  [Synthea<sup>TM</sup> Patient Generator](https://github.com/synthetichealth/synthea). Aus diesem Data Set werden die Dateien `patients.csv`, `observations.csv`, `procedures.csv` und `conditions.csv` der vorherigen Pathologien genutzt.

## Information der CSV-Dateien

| Datei| Beschreibung |
|------|-------------|
| [`conditions.csv`](#conditions) | Patient Status oder Diagnose der COVID-19/Allergy Patienten. |
| [`observations.csv`](#observations) | Analyse mit Vital-Parametern und Laborergebnissen der COVID-19/Allergy Patienten. |
| [`patients.csv`](#patients) | Demographische Daten der COVID-19/Allergy Patienten. |
| [`procedures.csv`](#procedures) | Prozeduren und Operationen Daten der COVID-19/Allergy Patienten. |

## Checksum der ursprünglichen Data Sets
### COVID-19
|Datei|Sum|
|-|-|
|patient.csv|5546755912481062969|
|observation.csv|6828304207460361826|
|condition.csv|8579072675289514469|
|procedure.csv|6236636528620667348|

### Allergy
|Datei|Sum|
|-|-|
|patient.csv|-7991106203008684058|
|observation.csv|604369861310068017|
|condition.csv|8446863690955095255|
|procedure.csv|-7480254982461391402|

# Beschreibung der CSV-Dateien.

## Conditions
### COVID-19 und Allergy
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| | Start | Date (`YYYY-MM-DD`) | `true` | Datum der Diagnose. |
| | Stop | Date (`YYYY-MM-DD`) | `false` | Datum der Heilung, wenn möglich |
| :old_key: | Patient | UUID | `true` | Foreign key zu dem Patient. |
| :old_key: | Encounter | UUID | `true` | Foreign key zu dem Encounter.  |
| | Code | String | `true` | SNOMED-CT |
| | Description | String | `true` | Beschreibung der Diagnose. |

## Observations
### COVID-19 und Allergy
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| | Date | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | `true` | Datum der Analyse. |
| :old_key: | Patient | UUID | `true` | Foreign key zu dem Patient. |
| :old_key: | Encounter | UUID | `true` | Foreign key zu dem Encounter. |
| | Code | String | `true` | Analyse oder Labortest nach LOINC |
| | Description | String | `true` | Beschreibung der Analyse oder Labortest. |
| | Value | String | `true` | Wert der Analyse. |
| | Units | String | `false` | Einheiten. |
| | Type | String | `true` | Datentyp von `Value`: `text` oder `numeric` |

## Patients
### COVID-19 und Allergy
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | Id | UUID | `true` | Primary Key. Unique Identifier der Patient. |
| | BirthDate | Date (`YYYY-MM-DD`) | `true` | Geburtsdatum. |
| | DeathDate | Date (`YYYY-MM-DD`) | `false` | Todesdatum. |
| | SSN | String | `true` | Sozialversicherung |
| | Drivers | String | `false` | Führerschein. |
| | Passport | String | `false` | Reisepass. |
| | Prefix | String | `false` | Präfix des Name, z.B. `Mr.`, `Mrs.`, `Dr.`, etc. |
| | First | String | `true` | Vorname. |
| | Last | String | `true` | Nachname. |
| | Suffix | String | `false` | Sufix des Name, z.B. `PhD`, `MD`, `JD`, etc. |
| | Maiden | String | `false` | Mädchenname. |
| | Marital | String | `false` |Familienstand. `M` ist verheiratet, `S` für Single. |
| | Race | String | `true` | Hautfarbe. |
| | Ethnicity | String | `true` | Ethnizität. |
| | Gender | String | `true` | Geschlecht. `M` für mänlich, `F` weiblich. |
| | BirthPlace | String | `true` | Geburtsort. |
| | Address | String | `true` | Straße und Hausnummer. |
| | City | String | `true` | Stadt. |
| | State | String | `true` | Bundesstaat. |
| | County | String | `false` | Bezirk. |
| | Zip | String | `false` | Postleitzahl. |
| | Lat | Numeric | `false` | Breite der Adresse. |
| | Lon | Numeric | `false` | Längengrad der Adresse. |
| | Healthcare_Expenses | `true` | Wieviel bezahlt den Patient. |
| | Healthcare_Coverage | `true` | Wieviel bezahlt die Krankenkasse. |

## Procedures
### COVID-19 und Allergy
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| | Date | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | `true` | Datum der Prozedur. |
| :old_key: | Patient | UUID | `true` | Foreign key zu dem Patient. |
| :old_key: | Encounter | UUID | `true` | Foreign key zu dem Encounter. |
| | Code | String | `true` | SNOMED-CT |
| | Description | String | `true` | Beschreibung der Prozedur. |
| | Base_Cost | Numeric | `true` | Grundkosten. |
| | ReasonCode | String | `false` | SNOMED-CT der Diagnose. |
| | ReasonDescription | String | `false` | Beschreibung der Diagnose. |