# Datenschutz-Folgenabschätzung

## Prädiktion des Krankheitsverlaufes bei COVID-19
### Kurzbeschreibung des Projektes

Die Erkrankungsschwere bei COVID-19 ist schwierig vorherzusagen. Eine prädiktives Modell basierend auf synthetischen Patientendaten soll helfen, den wahrscheinlichen Erkrankungsverlauf aufgrund verschiedener Parameter vorherzusagen und so frühzeitig eine geeignete Therapie einzuleiten. Dies kann die COVID-19 Morbidität und Mortalität potentiell signifikant reduzieren.

### Personenbezogene Daten
Die benutze Information sind **synthetische Daten**, bei denen personenbezogene Daten durch Simulation erstellt wurden.
- Id
- BIRTHDATE
- DEATHDATE
- SSN
- DRIVERS
- PASSPORT
- PREFIX
- FIRST
- LAST
- SUFFIX
- MAIDEN
- MARITAL
- RACE
- ETHNICITY
- GENDER
- BIRTHPLACE
- ADDRESS
- CITY
- STATE
- COUNTY
- ZIP
- LAT
- LON

Für unseren Projekt wurde ein Pseudonymisierungsverfahren durchgeführt bei dem nicht relevante Information für die Auswertung herausgenommen wurde (	`SSN, DRIVERS, PASSPORT, PREFIX, FIRST, LAST, SUFFIX, MAIDEN, BIRTHPLACE, ADDRESS, STATE` und `COUNTY`), Datums (`BIRTHDATE` und `DEATHDATE`) auf Jahr vergröbert und `Id` in `md5-Hash` umgewandelt.

Nur die Mitglieder dieses Projekts und das Skript [COVID19_Allergy_ETL.ipynb](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/COVID19_Allergy_ETL.ipynb) haben Zugriff auf die originale Daten.

### Risiken 

Mögliches Risiko 

**Datenverlust**: Bei Verlust der offizielle online Daten existiert eine zusätzliche Kopie der rohe Daten in einer Google Drive Instanz und in einem Rechner falls die Services von Google gestürzt werden. 

Datenmissbrauch (kurze Beschreibung):

Missbrauch durch Kombination mit Zusatz Wissen von Dritten (kurze Beschreibung):

anderes Risiko (kurze Beschreibung):


Grad des Risikos laut Risikoanalyse: **Geringes Risiko**
(siehe https://www.lda.bayern.de/de/thema_dsfa.html)


### Schutzmaßnahmen 

Welche Schutzmaßnahmen werden ergriffen um die Risiken zu neutralisieren?
- zusätzliche Kopie der rohe Daten in einer Google Drive Instanz und in einem Rechner gespeichert
