# Hinweise

Diese EDA beruht auf synthetisch generierten Datensätzen von Allergie und COVID-19 Patienten, die aus einer Datenbank abgerufen werden können. Die Extraktion und Transformation sind separat beschrieben und dokumentiert und können unter folgendem Link abgerufen werden:

[ETL](https://colab.research.google.com/github/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/COVID19_Allergy_ETL.ipynb)

Der Code zur EDA kann unter folgendem Link abgerufen werden:

[EDA](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/PREDICT_COVID_19_EDA.ipynb)

# Zentrale Forschungsfrage
Die zentrale Forschungsfrage des Projektes PREDICT COVID-19 ist es, Faktoren zu identifizieren, die mit einem schweren Verlauf der COVID-19 Erkrankung korrelieren. Dies könnte entscheidend bei der Einschätzung helfen, welche Patienten gefährdet für einen schweren Verlauf sind (Risikogruppen). Darüber hinaus sollen klinische und Laborparameter identifiziert werden, die mit einem schweren Verlauf korrelieren, um frühzeitig handeln zu können und die betroffenen Patienten einer Intensivtherapie zuzuführen.

# Methoden
Die grundlegende Beobachtung ist, dass einige COVID-19 Erkrankungen schwer verlaufen (Outcome: Endotracheale Intubation im Verlaufe der Krankheit), während der weit überwiegende Anteil der Erkrankungen mild verläuft. Einschlusskriterium war ein direkter SARS-Coronavirus-2 Nachweis mittels PCR (N=951). Patienten, die im Rahmen des Klinikaufenthaltes intubiert worden sind, wurden in die Studiengruppe "SEVERE COVID-19" (N=23) eingeschlossen, Patienten, die nicht intubiert wurden, in die Kontrollgruppe "MILD COVID-19" (N=928). Aufgrund einer Literaturrecherche sind folgende Faktoren im Rahmen einer Exploratory Data Analysis (EDA) genauer untersucht worden:

**1. Patientencharakteristika und Vorerkrankungen**

* Alter
* Geschlecht
* Body-Mass-Index (BMI)
* Koronare Herzerkrankung (SNMOED 53741008)

**2. Klinik**

* Sauerstoffgabe (SNOMED 371908008)
* Fieber (SNOMED 386661006)
* Geschmacksverlust (SNOMED 36955009)

**3. Laborwerte**

* Glomeruläre Filtrationsrate (LOINC 33914-3)
* Neutrophilen-zu Lymphozyten-Verhältnis im Blut (LOINC 770-8/731-0)

# Ergebnisse
## 1. Ein- und Ausschlusskriterien
* Insgesamt wurden die Datensätze von 951 Patienten analysiert , 348 wurden wegen nicht vorhandener oder negativer PCR ausgeschlossen (Abb. 1):

![Abbildung 1](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/Abbildung%201_Ein-%20und%20Ausschlusskriterien.v2.png)

## 2. Risikofaktorenanalyse
![Risikofaktoranalyse](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/Abbildung%202_Risikofaktorenanalyse.png)

### 2.1 Patientenbezogene Risikofaktoren

**2.1.1 Alter**

Abbildung 3: Violin- und Swarmplot (Alter)

![Abbildung 3](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/Abbildung%203_Swarm%2BViolin%20Alter.png)

Tabelle 1: Altersverteilung
|Parameter | Severe | Mild
|-----|-----|------|
|N    |23 |928 |  
Arithm. Mittelwert  |   65.17 | 41.79
Standardabweichung | 25.38 | 24.02
Min |       22 | 1
25% Q |       49| 22
50% Q |    68 | 39
75% Q |    83.5 | 61
Max |      104 | 111

_**Tabelle: Alter Statistischer Test**_
|Parameter| Test| P-Wert | Interpretation
|-----|-----|------|---|
|Alter | standard independent 2 sample t-test | 4.668598376174012e-06 | statistisch signifikant

**Zusammenfassung:**
* Das Durchschnittsalter der Patienten in der Gruppe "Severe COVID-19" war 65 Jahre
* Das Durchschnittsalter der Patienten in der Gruppe "Mild COVID-19" war 41 Jahre
* Der **Altersunterschied** ist **statistisch** signifikant (P < 5%, Welch-T-Test, 'pvalue=0.00022433935143062984')

**Interpretation:**

Ein **hohes Alter** ist vermutlich ein Risikofaktor für einen schweren Verlauf.

_Quellen_

* T-Test Dokumentation auf [scipy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html)
* Wikipedia-Eintrag zum [Welch-T-Test](https://en.wikipedia.org/wiki/Welch%27s_t-test)


**2.1.2 Geschlecht**

Das Geschlecht in beiden Gruppen wurde analysiert.

Abbildung 4: Geschlecht nach Gruppe

![Abbildung 4: Geschlecht nach Gruppe](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/Abbildung%204_Countplot_Geschlecht.s.png)

Tabelle 2: Geschlecht
|Parameter | Severe | Mild
|-----|-----|------|
|M (%) | 60,8 |48,9|  
| F (%) | 39,2 |51,1 |


**Zusammenfassung:**
* 14 von 23 (=60,8%) der Patienten in der Gruppe "Severe COVID-19" waren Männer.
* 454 von 928 (=48,9%) In der Gruppe "Mild COVID-19" waren Männern, 51,1% Frauen

**Interpretation:**

Das **männliche Geschlecht** ist vermutlich ein Risikofaktor für einen schweren Verlauf.


**2.1.3 Vorerkrankungen und weitere Risikofaktoren**

Es wurde gezielt nach den Vorerkrankungen **Koronare Herzerkrankung** und **Übergewicht/BMI > 30** gesucht (Abbildung 5 A und B). Außerdem wurde die Häufigkeit der Merkmale "Ethnicity/Race" und "Geschlecht" in den beiden Gruppen analysiert (Abbildung 5 C und D). Darüber hinaus wurde eine Korrelationsmatrix erstellt (Abbildung 5 E).

Es wurden folgende Spalten eingefügt:

1. GENDER

| GENDER_ID | GENDER |
|-|-|
| 1 | F|
| 2 | M|

2. RACE

| RACE_ID | RACE |
|-|-|
|1|white|
|2| black|
|3|asian|
|4|native|

3. BMI	

|Wert|Beschreibung|
|-|-|
|0 |Nein|
|1 |30+ - obesity (finding)| 
|2 |40+ - severely obese (finding)| 

4. CORONARY_HEART_DISEASE
	
|Wert|Beschreibung|
|-|-|
|0 |Nein|
|1 |Ja| 

![Abbildung 5](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/Abbildung%205_Vorerkrankungen%20und%20Patientencharakteristika.web.png)


**Zusammenfassung:**
* Es zeigt sich, dass die Merkmale **Übergewicht**, **Koronare Herzerkrankung**, **race=black** und das **männliche Geschlecht** häufiger in den Studiengruppe vertreten ist als in der Kontrollgruppe.
* Eine Korrelationsanalyse ergibt eine schwach positive Korrelation für diese Parameter mit der Erkrankungsschwere.
* Interessanterweise korreliert das Merkmal "Verstorben (DEATHYEAR vor 2021, also verstorben im Laufe der Studie" sehr stark negativ mit dem Verlauf.

**Interpretation:**

* Übergewicht, Koronare Herzerkrankung, race=black und das männliche Geschlecht sind vermutlich Risikofaktoren für einen schweren Verlauf, wenn auch die Gewichtung (relatives Risk Ratio) und die statistische Signifikanz nicht berechnet wurden.
* Schwer an COVID-19 erkrankte Patienten versterben häufiger als mild erkrankte (Abbildung 6):

![](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/Abbildung%206_Verstorben.png)


### 2.2 Symptome/Maßnahmen 

Es wurde gezielt nach **Fieber/FEVER**, **Sauerstoffgabe/Oxygen administration by mask** und **Geschmacksverlust/Loss of taste" gesucht (Abbildung 7 A-C und B). Darüber hinaus wurde eine Korrelationsmatrix erstellt (Abbildung 7 D).

Es wurden folgende Spalten eingefügt:

1. FEVER

|Wert|Beschreibung|
|-|-|
|0 |Nein|
|1 |Ja| 

2. O2ADM: Oxygen administration by mask (procedure)

|Wert|Beschreibung|
|-|-|
|0 |Nein|
|1 |Ja| 

3. LOSS_TASTE: Loss of taste

|Wert|Beschreibung|
|-|-|
|0 |Nein|
|1 |Ja| 


![Abbildung 7](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/Abbildung%207_Klinik.v2.png)


**Zusammenfassung:**
* Es zeigt sich, dass die Merkmale **Fieber** und **Sauerstoffgabe** häufiger sind in der Studiengruppe, allerdings ist der Geschmacksverlust häufiger in der Kontrollgruppe. 
* Eine Korrelationsanalyse ergibt dementsprechend eine positive Korrelation für Fieber und Sauerstoffgabe mit dem Verlauf, während der Geschmacksverlust negativ mit der Erkrankungsschwere korreliert.

**Interpretation:**

* Fieber und Sauerstoffgabe sind häufiger bei schweren Verläufen, Geschmacksverlust seltener.
* Anzumerken ist, dass es natürlich aufgrund der Intubation zwangsweise zu einer Beatmung und somit meistens Sauerstoffgabe kommt. Hier liegt eine potentielle Fehlerquelle. Es bleibt auszuwerten, ob die Maßnahme "Sauerstoffgabe" zeitlich vor der Intubation bei den Patienten codiert wurde, damit eine prädiktive Aussage möglich ist.

### 2.3 Labor

Es wurde gezielt nach der 
1. **Glomerulären Filtrationsrate (GFR)** als Surrogat-Marker für die **Nierenfunktion** (Abbildung 8 A) und nach dem
2. **Verhältnis** von **Neutrophilen Granulozyten** zu **Lymphozyten (NLR)** im Differentialblutbild (Studie kann [hier](https://www.springermedizin.de/covid-19/predictive-values-of-neutrophil-to-lymphocyte-ratio-on-disease-s/18590612) abgerufen werden.) als Surrogat-Marker für das Vorliegen bzw. Ausmaß der **Entzündung** (Abbildung 8 B). Die Korrelationsmatrix ist in Abbildung 8 C dargestellt.

Die folgenden Spalten wurden ergänzt:

|LOINC-CODE|Messung|Abkürzung|
|-|-|-|
|33914-3|	Glomerular filtration rate/1.73 sq M.predicted|GFR|
|731-0	| Lymphocytes [#/volume] in Blood by Automated count||
|751-8	| Neutrophils [#/volume] in Blood by Automated count||
| - |Neutrophilen/Lymphozyten Verhältnis   |NLR|

Abbildung 8A:

![Abbildung 8a](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/Abb.%208a_GFR.png)

Abbildung 8B: 

![Abbildung 8b](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/Abb.%208b_NLR.png)

Abbildung 8C:

![Abbildung 8c](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/Abb.%208c_LAB_CORR%20MATRIX.png)

**Deskriptive Statistik**

_**Tabelle 3: Labor GFR**_
|Parameter | Severe | Mild
|-----|-----|------|
N |    23 | 117
mean |      108.9 | 103.4
std    |   36.2 | 35.4
min     |   6.9  | 5.2
25%      | 91.6| 84.3
50%       |99.4 | 107.2
75%      |140.5 | 128.1
max      | 158.5  | 159.5

_**Tabelle 4: Labor NLR**_
|Parameter | Severe | Mild
|-----|-----|------|
N |    23 | 117
mean    |   5.2 | 2.6
std     | 2  | 0.8
min     |   1.8 | 1.3
25%      | 2.8 | 2
50%       |5 | 2.6
75%      |6 | 3.1
max      | 9.8  | 7.4

mean=Arithmetisches Mittel, std=Standardabweichung, min=kleinster Wert, max=größter Wert. Prozentangaben beziehen sich auf das IQR. Pandas Dokumentation [hier](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.describe.html). 

_**Tabelle 5: Laborparameter Statistische Tests**_
|Parameter| Test| P-Wert | Interpretation
|-----|-----|------|---|
GFR | standard independent 2 sample t-test | 0.4997317622557662 | Nicht signifikant
NLR  | Welch's unequal variances t-test | 5.588936551891042e-06 | Signifikant

**Zusammenfassung:**
* Es zeigt sich, dass das Neutrophilen-zu Lymphozytenverhältnis signifikant höher in der Studiengruppe ist. Der Unterschied in der GFR ist nur gering (leicht erhöht in der Studiengruppe) und statistisch nicht signifikant.
* Eine Korrelationsanalyse ergibt dementsprechend eine starke positive Korrelation für den Wert des NLR mit der Erkrankungsschwere. 

**Interpretation:**

* Eine starke Erhöhung des **NLR** könnte Hinweis auf einen schweren COVID-19 Verlauf sein.
* Anzumerken ist, dass der Zeitpunkt der Blutentnahme nicht genau definiert wurde (bei Aufnahme/vor Entlassung)


# Zusammenfassung/Einordnung

* Es konnte eine Korrelation zwischen verschiedenen Risikofaktoren und einem schweren COVID-19 Verlauf identifiziert werden. Dabei haben wir zwischen **patientenbezogenen**, **klinischen** und **Laborparametern** differenziert.
* Vor allem eine zeitliche Anordnung der Daten sollte erfolgen.
* Maschine Learning könnte verwendet werden, um klinische Entscheidungs-Bäume/Algorithmen zu erstellen.
* Ein Problem ist die kleine Gruppengröße der schwer erkrankten Patienten, die Fallzahl sollte erhöht werden.

# Relevanz

* Die Aussagen dieser Studie können helfen, konkrete Therapieempfehlungen bei nachgewiesener SARS-CoV-2 Infektion zu liefen
* Darüber hinaus können besonders vulnerable Gruppen identifiziert werden, diese sollten zuerst geimpft und besonders geschützt werden.
* Diese Datensätze könnten potenziell in Bezug zu weiteren klinischen COVID-19 Studien gesetzt werden. Eine Sammlung findet sich unter folgendem Link:

https://www.rki.de/DE/Content/InfAZ/N/Neuartiges_Coronavirus/Therapie/klin_Studien_Tab.html


# Quellen

1. [Seaborn (Tutorial)](https://seaborn.pydata.org/tutorial/data_structure.html)
2. [pandas](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.describe.html) 
3. [t Test using scipy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html)
4. [t Test auf Wikipedia](https://en.wikipedia.org/wiki/Welch%27s_t-test)

# Versionen

|Bibliothek|Version|
|-|-|
| pandas |1.1.5|
| numpy |1.19.5|
| sqlite3 |2.6.0|
| matplotlib |3.2.2|
| seaborn |0.11.1|
| scipy | 1.4.1|
| google|2.0.3|
| dexplot | 0.1.4 |
