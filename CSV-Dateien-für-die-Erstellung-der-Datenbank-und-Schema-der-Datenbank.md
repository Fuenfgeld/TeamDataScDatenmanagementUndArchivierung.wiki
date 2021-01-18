# CSV Dateien zum Erstellun der Datenbank und Views

# CSV/Tabellen

| Datei| Beschreibung |
|------|-------------|
| [`conditions_cov.csv`](#conditions) | Patient Status oder Diagnose der COVID-19 Patienten. |
| [`conditions_alle.csv`](#conditions) | Patient Status oder Diagnose der Allergy Patienten. |
| [`encounters_cov.csv`](#encounters) | Fall Daten der COVID-19 Patienten. |
| [`encounters_alle.csv`](#encounters) | Fall Daten der Allergy Patienten. |
| [`observations_cov.csv`](#observations) | Analyse mit vital Parameter und Labor Ergebnisse der COVID-19 Patienten. |
| [`observations_alle.csv`](#observations) | Analyse mit vital Parameter und Labor Ergebnisse der Allergy Patienten. |
| [`patients_cov.csv`](#patients) | Demographische Daten der COVID-19 Patienten. |
| [`patients_alle.csv`](#patients) | Demographische Daten der Allergy Patienten. |

Information der CSV-Tabelle.

# Conditions
## COVID-19 und Allergy
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| | Start | Date (`YYYY-MM-DD`) | `true` | Datum der Diagnose. |
| | Stop | Date (`YYYY-MM-DD`) | `false` | Datum der Heilung, wenn möglich |
| :old_key: | Patient | UUID | `true` | Foreign key zu dem Patient. |
| :old_key: | Encounter | UUID | `true` | Foreign key zu dem Encounter.  |
| | Code | String | `true` | SNOMED-CT |
| | Description | String | `true` | Beschreibung der Diagnose. |

# Encounters
## COVID-19 und Allergy
| | Spalten Name | Data Type | Required? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | Id | UUID | `true` | Primary Key. Unique Identifier des Falls. |
| | Start | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | `true` | Anfang des Falls. |
| | Stop | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | `false` | Ende des Falls. |
| :old_key: | Patient | UUID | `true` | Foreign key zu dem Patient. |
| | Organization | UUID | `true` | Organization Id. |
| | Provider | UUID | `true` | Provider Id. |
| | Payer | UUID | `true` | Payer Id. |
| | EncounterClass | String | `true` | Art des Falls: mögliche Werte( `ambulatory`, `emergency`, `inpatient`, `wellness`, oder `urgentcare` )|
| | Code | String | `true` | SNOMED-CT |
| | Description | String | `true` | Beschreibung des Falls. |
| | Base_Encounter_Cost | Numeric | `true` | Grundkosten des Falls, **keine** Kosten von Medikation, Impfungen, Prozedur, oder andere Dienste. |
| | Total_Claim_Cost | Numeric | `true` | Gesamtkosten. |
| | Payer_Coverage | Numeric | `true` | Menge an Kosten für den Zahler. |
| | ReasonCode | String | `false` | SNOMED-CT. |
| | ReasonDescription | String | `false` | Beschreibung des Codes. |

# Observations
## COVID-19 und Allergy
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

# Schema der Datenbank

![projekt_covid_allergy_schema](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/projekt_covid_allergy.png)