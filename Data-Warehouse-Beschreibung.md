# Tabellen in Data Warehouse

## Dimention Tabellen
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

## Fakten Tabellen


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
| | LOINC | VARCHAR | `true` | Foreign Key zu dimLoinc |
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
| | SNOMED | VARCHAR | `true` | Foreign Key zu dimSnomed |





# Patients
## COVID-19 und Allergy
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

# Procedures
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

Die Datenbank hat auch 4 Views für weiteren Analysen.

# Views

# COVID-19 Patienten und Alter
## v_age_cov
| Spalten Name | Data Type | Beschreibung |
|-------------|-----------|-----------|
| Patient_cov | UUID | PatientId |
| AGE | Integer | Berechnete Alter der Patient an der erste Aufnahme|


# Allergy Patienten und Alter
## v_age_alle
| Spalten Name | Data Type | Beschreibung |
|-------------|-----------|-----------|
| Patient_allergy | UUID | PatientId |
| AGE | Integer | Berechnete Alter der Patient an der erste Aufnahme|

# Alle Patienten zusammen
## v_patients
| Spalten Name | Data Type | Beschreibung |
|-------------|-----------|-----------|
| PATIENT_Id | UUID | Primary Key. Unique Identifier der Patient. |
| BirthDate | Date (`YYYY-MM-DD`) | Geburtsdatum. |
| DeathDate | Date (`YYYY-MM-DD`) | Todesdatum. |
| Marital | String |Familienstand. `M` ist verheiratet, `S` für Single. |
| Race | String | Hautfarbe. |
| Ethnicity | String | Ethnizität. |
| Gender | String | Geschlecht. `M` für mänlich, `F` weiblich. |
| CITY | String | Stadt. |
| AGE | Integer | Berechnete Alter. |
| file | String | Ursprung der Patient: `covid-19` oder `allergy` |

# Alle Fälle zusammen
## v_encounters
| Spalten Name | Data Type | Beschreibung |
|-------------|-----------|-----------|
| INCOUNTER_Id | UUID | Primary Key. Unique Identifier der Fall. |
| START | Date (`YYYY-MM-DD`) | Aufnahmedatum. |
| STOP | Date (`YYYY-MM-DD`) | Entlassungsdatum. |
| PATIENT_Id | UUID | Primary Key. Unique Identifier der Patient. |
| CODE| String | SNOMED-CT. |
| DESCRIPTION | String | Beschreibung des Falls. |
| BASE_ENCONTER_COST | Integer | Grundkosten des Falls, keine Kosten von Medikation, Impfungen, Prozedur, oder andere Dienste. |
| TOTAL_CLAM_COST | Integer | Gesamtkosten. |
| PAYER_COVERAGE | Integer | Menge an Kosten für den Zahler. |
| file | String | Ursprung der Encounter: `covid-19` oder `allergy` |

# Stern Schema der Data Warehouse

![projekt_covid_allergy_schema](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/projekt_covid_allergy.png)