# CSV Dateien für Auswertung

# CSV

| Datei| Beschreibung |
|------|-------------|
| [`conditions_description_patient_alle.csv`](#conditions) | Mengen an Patienten by Status oder Diagnose in der Datei `conditions_alle.csv`. |
| [`conditions_description_patient_cov.csv`](#conditions) | Mengen an Patienten by Status oder Diagnose in der Datei `conditions_cov.csv`. |
| [`encounter_description_alle.csv`](#encounters) | Mengen an Patienten by Status oder Diagnose in der Datei `encounters_alle.csv`. |
| [`encounter_description_cov.csv`](#encounters) | Mengen an Patienten by Status oder Diagnose in der Datei `encounters_cov.csv`. |
| [`encounter_reasondescription_alle.csv`](#encounters) | Mengen an Patienten by Status oder Diagnose für die Aufnahme in der Datei `encounters_alle.csv`. |
| [`encounter_reasondescription_cov.csv`](#encounters) | Mengen an Patienten by Status oder Diagnose für die Aufnahme in der Datei `encounters_cov.csv`. |
| [`observations_description_patient_alle.csv`](#observations) | Mengen an Patienten by Analyse oder vital Parameter in der Datei `observations_alle.csv`. |
| [`observations_description_patient_cov.csv`](#observations) | Mengen an Patienten by Analyse oder vital Parameter in der Datei `observations_cov.csv`. |

Information der CSV.

# Conditions
## COVID-19 und Allergy
|  Spalten Name | Data Type | Beschreibung |
|-------------|-----------|-------------|
| DESCRIPTION | String | Beschreibung der Diagnose. |
| C_PATIENTS_ALLE/C_PATIENTS_COV| Integer | Menge an Patienten mit der Diagnose. |

# Encounters
## COVID-19 und Allergy
|  Spalten Name | Data Type | Beschreibung |
|-------------|-----------|-------------|
| DESCRIPTION/REASONDESCRIPTION | String | Beschreibung der Diagnose [für die Aufnahme]. |
| C_PATIENTS_ALLE/C_PATIENTS_COV| Integer | Menge an Patienten mit der Diagnose. |

# Observations
## COVID-19 und Allergy
|  Spalten Name | Data Type | Beschreibung |
|-------------|-----------|-------------|
| DESCRIPTION | String | Beschreibung der Analyse. |
| C_PATIENTS_ALLE/C_PATIENTS_COV| Integer | Menge an analysierten Patienten durch die Analyse. |

