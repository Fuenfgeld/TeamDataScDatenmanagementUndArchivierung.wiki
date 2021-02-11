# System Umgebung



### Aufbewahrungsort der Daten (Google DOCS)
- Google Server
- Das backup und die Sicherheit wird von google gewährleistet
- Ausführungsort Docker Container auf Google Servern
  
### Versionen und Data Set
- Skript Sprache: Python 3.6.9 ()
- Platform: Jupyter Notebook in Google Computer Engine-Back-End in Python 3
- Data Set: Synthea<sup>TM</sup> Patient Generator

## [COVID19_Allergy_ETL.ipynb](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/COVID19_Allergy_ETL.ipynb)

### Benutzte Bibliotheken und Versionen

|Bibliothek|Version|
|-|-|
| csv |1.0|
| pandas |1.1.5|
| numpy |1.19.5|
| sqlite3 |2.6.0|
| hashlib |3.9|
| google|2.0.3|

### Values der Checksum der ursprünglichen Data Set
**COVID-19**
|Datei|Sum|
|-|-|
|patient.csv|5546755912481062969|
|observation.csv|6828304207460361826|
|condition.csv|8579072675289514469|
|procedure.csv|6236636528620667348|

**Allergy**
|Datei|Sum|
|-|-|
|patient.csv|-7991106203008684058|
|observation.csv|604369861310068017|
|condition.csv|8446863690955095255|
|procedure.csv|-7480254982461391402|

## [PREDICT_COVID_19_EDA.ipynb](https://github.com/Fuenfgeld/TeamDataScDatenmanagementUndArchivierung/blob/main/PREDICT_COVID_19_EDA.ipynb)

|Bibliothek|Version|
|-|-|
| pandas |1.1.5|
| numpy |1.19.5|
| sqlite3 |2.6.0|
| matplotlib |3.2.2|
| seaborn |0.11.1|
| scipy | 1.4.1|
| google|2.0.3|
| dexplot|0.1.4|