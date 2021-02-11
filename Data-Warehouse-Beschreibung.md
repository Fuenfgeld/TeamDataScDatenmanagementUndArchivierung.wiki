# Schema des Data Warehouses

![projekt_covid_allergy_schema](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/projekt_covid_allergy.png)

# Tabellen und Views in Data Warehouse

Um diesen Projekt durchzuführen wird ein Data Warehouse mit Sternschema als Datenmodell. Diese bestehet aus Dimensionstabellen, Faktentabellen und Views.
 
## Dimension Tabellen

Die Dimensionstabellen speichern die „beschreibenden“ Daten oder Metadaten wie LOINC-CODE oder IDs.
### dimPatient
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | Id | VARCHAR | `true` | Primary Key. `md5-hash` |
| | BIRTHYEAR | INTEGER | `false` | Geburtsjahr. |
| | DEATHYEAR | INTEGER | `false` | Todesjahr. |
| | LAT | NUMERIC | `false` | Breite der Adresse. |
| | LON | NUMERIC | `false` | Längengrad der Adresse. |
| | Healthcare_Expenses | NUMERIC|`false` | Wieviel bezahlt den Patient. |
| | Healthcare_Coverage |NUMERIC |`false` | Wieviel bezahlt die Krankenkasse. |

### dimCity
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | ID | INTEGER | `true` | Primary Key. |
| | CITY | VARCHAR | `true` | Name der Stadt. |

### dimEthnicity
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | ID | INTEGER | `true` | Primary Key. |
| | ETHNICITY | VARCHAR | `true` | Ethnisch. |

### dimGender
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | ID | INTEGER | `true` | Primary Key. |
| | GENDER | VARCHAR | `true` | Geschlecht (`M`, `F`). |

### dimLoinc
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | CODE | VARCHAR | `true` | LOINC Code. |
| | DESCRIPTION | VARCHAR | `true` | Analyse oder Labortest nach LOINC. |

### dimSnomed
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | CODE | VARCHAR | `true` | SNOMED-CT Code. |
| | DESCRIPTION | VARCHAR | `true` | Beschreibung der Diagnose/Prozedur. |

### dimMarital
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | ID | INTEGER | `true` | Primary Key. |
| | MARITAL | VARCHAR | `true` | Familienstand (`M`, `S`). |

### dimRace
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | ID | INTEGER | `true` | Primary Key. |
| | RACE | VARCHAR | `true` | Hautfarbe. |

### dimStudy
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | ID | INTEGER | `true` | Primary Key. |
| | STUDY | VARCHAR | `true` | Ursprung des Datasets. |

## Faktentabellen

Die Faktentabellen verwalten die Daten und enthalten Kenn- oder Ergebniszahlen wie Ergebnisse der Messungen oder Beobachtungen.

### factCondition
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
|:old_key:  | PATIENT_PSPID | VARCHAR | `true` | Foreign Key zu dimPatient. |
| | BIRTHYEAR | INTEGER | `false` | Geburtsjahr. |
| | DEATHYEAR | INTEGER | `false` | Todesjahr. |
|:old_key: | MARITAL_ID | INTEGER | `false` | Foreign Key zu dimMarital. |
|:old_key: | RACE_ID | INTEGER | `false` | Foreign Key zu dimRace. |
|:old_key: | ETHNICITY_ID | INTEGER | `false` | Foreign Key zu dimEthnicity. |
|:old_key: | GENDER_ID | INTEGER | `false` | Foreign Key zu dimGender. |
|:old_key: | CITY_ID | INTEGER | `false` | Foreign Key zu dimCity. |
|:old_key: | STUDY_ID | INTEGER | `false` | Foreign Key zu dimStudy. |
| | AGE | INTEGER | `false` | Alter. |
| | START | DATE (`YYYY-MM-DD`) | `true` | Datum der Diagnose. |
| | STOP | DATE (`YYYY-MM-DD`) | `false` | Datum der Heilung, wenn möglich. |
| | SNOMED | VARCHAR | `true` | Foreign Key zu dimSnomed (SNOMED-CT) |

### factObservation
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
|:old_key:  | PATIENT_PSPID | VARCHAR | `true` | Foreign Key zu dimPatient. |
| | BIRTHYEAR | INTEGER | `false` | Geburtsjahr. |
| | DEATHYEAR | INTEGER | `false` | Todesjahr. |
|:old_key: | MARITAL_ID | INTEGER | `false` | Foreign Key zu dimMarital. |
|:old_key: | RACE_ID | INTEGER | `false` | Foreign Key zu dimRace. |
|:old_key: | ETHNICITY_ID | INTEGER | `false` | Foreign Key zu dimEthnicity. |
|:old_key: | GENDER_ID | INTEGER | `false` | Foreign Key zu dimGender. |
|:old_key: | CITY_ID | INTEGER | `false` | Foreign Key zu dimCity. |
|:old_key: | STUDY_ID | INTEGER | `false` | Foreign Key zu dimStudy. |
| | AGE | INTEGER | `false` | Alter. |
| | DATE | DATE (`yyyy-MM-dd'T'HH:mm'Z'`) | `true` | Datum der Analyse. |
| | LOINC | VARCHAR | `true` | Foreign Key zu dimLoinc (LOINC-CODE)|
| | VALUE | VARCHAR | `true` | Wert der Analyse. |
| | UNITS | VARCHAR | `false` | Einheiten. |

### factProcedure
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
|:old_key:  | PATIENT_PSPID | VARCHAR | `true` | Foreign Key zu dimPatient. |
| | BIRTHYEAR | INTEGER | `false` | Geburtsjahr. |
| | DEATHYEAR | INTEGER | `false` | Todesjahr. |
|:old_key: | MARITAL_ID | INTEGER | `false` | Foreign Key zu dimMarital. |
|:old_key: | RACE_ID | INTEGER | `false` | Foreign Key zu dimRace. |
|:old_key: | ETHNICITY_ID | INTEGER | `false` | Foreign Key zu dimEthnicity. |
|:old_key: | GENDER_ID | INTEGER | `false` | Foreign Key zu dimGender. |
|:old_key: | CITY_ID | INTEGER | `false` | Foreign Key zu dimCity. |
|:old_key: | STUDY_ID | INTEGER | `false` | Foreign Key zu dimStudy. |
| | AGE | INTEGER | `false` | Alter. |
| | DATE | DATE (`yyyy-MM-dd'T'HH:mm'Z'`) | `true` | Datum der Analyse. |
| | SNOMED | VARCHAR | `true` | Foreign Key zu dimSnomed (SNOMED-CT)|

## Views

Die Views dienen die Erleichterung der Data Analysis, sodass die `joins` in den Views schon eingebaut sind.

### v_patients
| Spalten Name | Data Type |
|-------------|-----------|
| PATIENT | VARCHAR |
|BIRTHYEAR | INTEGER |
|DEATHYEAR | INTEGER |
|MARITAL | VARCHAR |
|RACE | VARCHAR |
|ETHNICITY | VARCHAR |
|GENDER | VARCHAR |
|CITY | VARCHAR |
| AGE | INTEGER |
|STUDY | VARCHAR |

### v_conditions
| Spalten Name | Data Type |
|-------------|-----------|
| PATIENT | VARCHAR |
|BIRTHYEAR | INTEGER |
|DEATHYEAR | INTEGER |
|MARITAL | VARCHAR |
|RACE | VARCHAR |
|ETHNICITY | VARCHAR |
|GENDER | VARCHAR |
|CITY | VARCHAR |
| AGE | INTEGER |
|START|DATE|
|STOP|DATE|
|SNOMED|VARCHAR|
|DESCRIPION|VARCHAR|
|STUDY | VARCHAR |

### v_observations
| Spalten Name | Data Type |
|-------------|-----------|
| PATIENT | VARCHAR |
|BIRTHYEAR | INTEGER |
|DEATHYEAR | INTEGER |
|MARITAL | VARCHAR |
|RACE | VARCHAR |
|ETHNICITY | VARCHAR |
|GENDER | VARCHAR |
|CITY | VARCHAR |
|AGE | INTEGER |
|DATE|DATE|
|LOINC|VARCHAR|
|DESCRIPION|VARCHAR|
|STUDY | VARCHAR |

### v_procedures
| Spalten Name | Data Type |
|-------------|-----------|
| PATIENT | VARCHAR |
|BIRTHYEAR | INTEGER |
|DEATHYEAR | INTEGER |
|MARITAL | VARCHAR |
|RACE | VARCHAR |
|ETHNICITY | VARCHAR |
|GENDER | VARCHAR |
|CITY | VARCHAR |
|AGE | INTEGER |
|DATE|DATE|
|SNOMED|VARCHAR|
|DESCRIPION|VARCHAR|
|STUDY | VARCHAR |
