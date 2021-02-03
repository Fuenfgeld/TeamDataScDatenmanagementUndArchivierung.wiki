# Datenschutz-Folgenabschätzung

## Projektname bzw. DV-Verfahren/DV-Anwendung

### Kurzbeschreibung des Projektes (Zweckbestimmung)

- Systematische Beschreibung der geplanten Verarbeitungsvorgänge und der Zwecke der Verarbeitung ggf. einschließlich der von dem Verantwortlichen verfolgten berechtigten Interessen- z. B. Prüfung der Regelbeispiele des Art. 35 Abs. 3 DS-GVO:
  - Dient die Verarbeitung der Bewertung konkreter Persönlichkeitsaspekte zur Vorbereitung von Entscheidungen, die natürliche Personen erheblich beeinträchtigen können? Bejahendenfalls: DSFA notwendig.
  - Werden umfangreich personenbezogene Daten verarbeitet, aus denen sich die rassische oder ethnische Herkunft, politische Meinungen, religiöse oder weltanschauliche Überzeugungen, Gewerkschaftszugehörig­keiten, genetische Informationen oder biometrische Daten zur eindeutigen Identifizierung einer natürlichen Person, Gesundheitsdaten oder Daten zum Sexualleben oder sexuellen Orientierung, strafrechtliche Verurteilungen, Straftaten oder damit zusammenhängende Sicherungs­maßregeln ergeben? Bejahendenfalls: DSFA notwendig.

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
- HEALTHCARE_EXPENSES
- HEALTHCARE_COVERAGE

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
