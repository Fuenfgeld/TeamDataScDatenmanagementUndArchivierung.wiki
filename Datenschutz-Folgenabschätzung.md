# Datenschutz-Folgenabschätzung

## Prädiktion des Krankheitsverlaufes bei COVID-19
### Kurzbeschreibung des Projektes

Die Erkrankungsschwere bei COVID-19 ist schwierig vorherzusagen. Eine prädiktives Modell basierend auf synthetischen Patientendaten soll helfen, den wahrscheinlichen Erkrankungsverlauf aufgrund verschiedener Parameter vorherzusagen und so frühzeitig eine geeignete Therapie einzuleiten. In dem Projekt PREDICT-COVID-19 wird aus einem virtuellen, synthetischen Datensatz von Patienten unterschiedlicher Krankheitsgruppen eine Studiengruppe und eine Referenzgruppe mit jeweils positiven RNA-Test auf SARS-CoV2 vorgenommen. Durch die offene Präsentation des Projektes, soll ein beispielhafter Workflow zur Exploration, Selektion, Zusammenführung und Analyse von Datenbanken in einer Collaboration aus mehreren teils offenen, teils proprietären Datenverabeitungs-, Projektmanagement-, Datenbereitstellungs- und Präsentationssytemen zu erstellen. 

Die folgende Bewertung der Datenschutz-Folge-Abschätzung (DSFA) findet ebenso exemplarische Anwendung, hierbei geht es nicht um die konkrete Bewertung eines tatsächlichen Anwendungsfall, da lediglich synthetische, als Kursmaterialien bereitgestellt Daten verarbeitet werden. 
Dies kann die COVID-19 Morbidität und Mortalität potentiell signifikant reduzieren.

Die Bewertung zur Prüfung der Regelbeispiele des Art. 35 Abs. 3 DS-GVO:
a)      Dient die Verarbeitung der Bewertung konkreter Persönlichkeitsaspekte zur Vorbereitung von Entscheidungen, die natürliche Personen erheblich beeinträchtigen können? Bejahendenfalls: DSFA notwendig.
b)      Werden umfangreich personenbezogene Daten verarbeitet, aus denen sich die rassische oder ethnische Herkunft, politische Meinungen, religiöse oder weltanschauliche Überzeugungen, Gewerkschaftszugehörig­keiten, genetische Informationen oder biometrische Daten zur eindeutigen Identifizierung einer natürlichen Person, Gesundheitsdaten oder Daten zum Sexualleben oder sexuellen Orientierung, strafrechtliche Verurteilungen, Straftaten oder damit zusammenhängende Sicherungs­maßregeln ergeben? Bejahendenfalls: DSFA notwendig.

Sollten hier tatsächliche Patientendaten zur Anwendung kommen, wäre in jedem Fall zur prüfen, ob selbst bei einer Pseudonymisierung Rückschlüsse auf Identitäten durch das Vorliegen großer verknüpfter, teilweise aus Freitextfeldern bestehender Daten ermöglicht werden. Da die Speicherung ausschließlich in der Cloud stattfindet, kann eine Speicherung im Ausland per se nicht ausgeschlossen werden. 

ad a) Ist bei Zutreffen des oben genannten Abschnitts gegeben. Unabhängig davon ist der Datensatz umfassend und enthält neben Klartextnamen auch Abrechnungsinformationen, Vorerkrankungen, Infektionsstatus und weitere. 
ad b) Gesundheitsdaten sind enthalten. 

Es erfolgt eine Pseudonymisierung der Patientendaten (s.u.) um die Umsetzung dieser Maßnahme zu demonstrieren. 

### Personenbezogene Daten
Welche Personenbezogene Daten werden erfasst?

Die benutze Information sind **synthetische Daten**, bei denen personenbezogene Daten durch Simulation erstellt wurden.
Hierunter zählen folgende Datengruppen, welche in den nachfolgenden Attributen in der Datenbank enthalten sind: 

Name, Geburtsdatum, Adresse, Rufnummer, Rechnungsdaten, Gesundheitsdaten, ethnische Daten, Religionszugehörigkeit, Straffälligkeiten sowie Daten über Kinder; genetische und biometrische Daten, Standortdaten.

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

#### Anonymisierung/ Pseudonymisierung/ Verschlüsselung der Daten

Für unseren Projekt wurde ein Pseudonymisierungsverfahren durchgeführt, bei dem nicht relevante Informationen für die Auswertung herausgenommen wurden (	`SSN, DRIVERS, PASSPORT, PREFIX, FIRST, LAST, SUFFIX, MAIDEN, BIRTHPLACE, ADDRESS, STATE` und `COUNTY`), Daten (`BIRTHDATE` und `DEATHDATE`) wurden auf das Jahr vergröbert (Zeit und Tag gestrichen) und `Id` in `md5-Hash` umgewandelt.

#### Zugriff

Der Zugriff auf die Datenbank selbst kann auf Anwenderebene und auf Dokumentenebene individuell beschränkt werden. Frei zugänglich sind alle über dieses Repository geteilten Auswertungen und Datenbankauszüge, inklusive graphischer Darstellungen. 

Nur die Mitglieder dieses Projekts haben Zugriff auf die originalen Daten. Diese Zugriff wird für die Verwendung der Skripts  [COVID19_Allergy_ETL.ipynb](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/COVID19_Allergy_ETL.ipynb) und [PREDICT_COVID_19_EDA.ipynb](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/PREDICT_COVID_19_EDA.ipynb)
benötigt.

### Risiken 

**Datenverlust**: 
Aufgrund der offenen Plattformen ist das Risiko als hoch zu bewerten. Ein Passwortschutz besteht lediglich auf die Datenbank. Das Risiko wird in Kauf genommen, da es sich lediglich um einen exemplarischen Ablauf synthetischer Daten handelt. Ein Back-up ist an anderer Stelle erstellt worden (Cloud-Dienst der Charité-Universitätsmedizin Berlin).

**Datenmissbrauch (kurze Beschreibung):**
Der aktuelle Workflow ist für die Verarbeitung von Patientendaten nicht geeignet. Das Risiko des Datenmissbrauches dürfte insbesondere durch niederschwelliges Teilen der Datenbankzugänge durch Dritte bestehen, wenn keine technischen Maßnahmen eingesetzt werden um dies zu verhindern. Der Zugriff auf die Datenbank und das Teilen der Ergebnisse müssten stark beschränkbar sein. 

**Grad des Risikos laut Risikoanalyse:** **Geringes Risiko**
Im Falle des Einsatzes echter personenbezogener Daten wäre dieses **hoch**. 

(siehe [https://www.lda.bayern.de/de/thema_dsfa.html](https://www.lda.bayern.de/de/thema_dsfa.html))

### Schutzmaßnahmen 

Aktuell ist das Teilen der Inhalte gewünscht, sodass die Plattformen und die Collaborationswege exemplarische demonstriert werden. Die Schutzmaßnahmen könnten durch eine Pseudonymisierung der Datenbank, Einschränken des Verarbeitungszweckes, organisatorische Maßnahmen und individuelle Zugriffskontrolle verbessert werden. 