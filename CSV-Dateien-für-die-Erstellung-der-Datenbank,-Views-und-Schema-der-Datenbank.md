# Schema des Data Warehouses

![projekt_covid_allergy_schema](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/projekt_covid_allergy.png)

# Tabellen und Views in Data Warehouse

Um diesen Projekt durchzuführen wird ein Data Warehouse mit Sternschema als Datenmodell. Diese bestehet aus Dimensionstabellen, Faktentabellen und Views.
 
## Folgende Dimensions-Tabellen existiren im Data Warehouse 
### dimPatient
### dimCity
### dimEthnicity
### dimGender
### dimLoinc
### dimSnomed
### dimMarital
### dimRace
### dimStudy
## Faktentabellen

## Folgende Fakten-Tabellen existiren im Data Warehouse 
### factCondition
### factObservation
### factProcedure
## Views

## Folgende Views existiren im Data Warehouse 
### v_patients
### v_conditions
### v_observations
### v_procedures

