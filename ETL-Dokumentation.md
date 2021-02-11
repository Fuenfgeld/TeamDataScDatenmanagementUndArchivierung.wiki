# ETL Strecke und Implementierung von Data Warehouse mit der Information von COVID-19 und Allergy

Das Skript [COVID19_Allergy_ETL.ipynb](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/COVID19_Allergy_ETL.ipynb) extraiert die Information der CSV-Dateien von **COVID-19** und **Allergy** aus dem Data Set  [Synthea<sup>TM</sup> Patient Generator](https://github.com/synthetichealth/synthea). Aus diesem Data Set werden die Dateien `patients.csv`, `observations.csv`, `procedures.csv` und `conditions.csv` von den vorherigen Pathologien genutzt.

Obwohl diese Daten synthetisch sind, werden die Patienten ID durch MD5-Hash-Strings ersetzt, Geburtsdatum und Todesdatum zu Geburtsjahr und Todesjahr vergröbert, um eine Pseudonymisierung zu simulieren. Noch dazu werden andere (für unseres Projekt) nicht relevante Spalten nicht verwendet.

Die transformierten "rohen" Daten werden im  Data Warehouse gespeichert. Sie sind die Basis der Dimensionen und Fakten Tabellen. Für das Data Warehousing wird ein Stern Schema zusammen mit Views erstellt, um das Online Analytical Processing zu erleichtern. Am Ende werden die Tabellen mit den rohen Daten gelöscht, sodass ein Wiederauffinden der Personen nicht mehr möglich ist.

Der Quellcode zusammen mit der detaillierten Dokumentation Schritt für Schritt des ETL-Prozess und Erstellung des Data Warehouse befinden sich hier [COVID19_Allergy_ETL.ipynb](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/COVID19_Allergy_ETL.ipynb)