# bigdata_sys
Big Data systems (Master's Degree in Artificial Intelligence and Big Data | LinkiaFP)

## Project folder structure
```
bigdata_sys/
├── .venv/ [.gitignore]
├── handover/
|   ├── doing/
|   ├── done/
|   └── temp/
|
├── scripts/
|   └── download_dataset.sh
|
├── src/
|   ├── activities/
|   |   └── RA1/
|   |   |   ├── lesson_01/
|   |   |   |   ├── data/
|   |   |   |   ├── notebooks/
|   |   |   |   └── scripts/
|   |   |   |   
|   |   |   └── lesson_02/
|   |   |       ├── data/
|   |   |       |   ├── ventas_con_problemas.csv
|   |   |       |   ├── ventas_con_problemas.xlsm
|   |   |       |   ├── ventas_con_problemas.xlsx
|   |   |       |   └── ventas_limpias.csv
|   |   |       ├── notebooks/
|   |   |       |   ├── 2_5_1_analysing_dataset.ipynb
|   |   |       |   └── 2_5_2_cleaning_dataset.ipynb
|   |   |       |
|   |   |       └── scripts/
|   |   |           ├── 2_1_DDL_DML.sql
|   |   |           ├── 2_5_1_analysing_dataset.py
|   |   |           └── 2_5_1_analysing_dataset.py
|   |   |
|   |   └── RA2/
|   |   |   └── lesson_03/
|   |   |       └── data/
|   |   |       |   ├── iris.csv
|   |   |       |   ├── iris.xlsx
|   |   |       |   ├── KIPs-area-gestion-hospitalaria.xlsx
|   |   |       |   └── Ventas_Electronica_PowerBI_2022_2026.xlsx 
|   |   |       ├── notebooks/
|   |   |       |   └── 3_3_iris_dataset.ipynb
|   |   |       |
|   |   |       └── scripts/
|   |   |           └── 3_3_iris_dataset.py
|   |   |
|   |   └── RA3/
|   |   |   └── lesson_04/
|   |   |       └── data/
|   |   |       |   └── ml-20m 
|   |   |       |       └── README.txt
|   |   |       |
|   |   |       ├── notebooks/
|   |   |       |   ├── 4_1_pan_pol_comparison.ipynb
|   |   |       |   ├── 4_2_pyspark_db.ipynb
|   |   |       |   └── 4_6_pyspark_mapreduce.ipynb
|   |   |       |
|   |   |       └── scripts/
|   |   |           ├── 4_1_pan_pol_comparison.py
|   |   |           ├── 4_2_pyspark_db.py
|   |   |           └── 4_6_pyspark_mapreduce.py
|   |   |
|   |   └── RA4/
|   |   |   └── lesson_05/
|   |   |       └── data/
|   |   |       |   ├── Iris.csv
|   |   |       |   ├── iris.data
|   |   |       |   └── ventas_con_problemas.csv 
|   |   |       |
|   |   |       ├── notebooks/
|   |   |       |
|   |   |       └── scripts/
|   |   |
|   |   ├── reports/ [.gitignore]
|   |   └── temp/
|   | 
|   ├── config/
|   |   ├── __init__.py
|   |   ├── ctypes.py
|   |   ├── globals.py
|   |   └── paths.py
|   |   
|   ├── helpers/
|   |   ├── charts.py
|   |   ├── console.py
|   |   └── validations.py
|   | 
|   └── lessons/
|
├── .gitignore
├── LICENSE
└── README.md [this MD file]
```

## Data
This proyect use the following data
### RA1 > Activities > Mandatory
Random text on <a href="./src/activities/RA1/lesson_01/data/chiquito-ipsum.txt">Chiquito Ipsum</a><br>
Random text on <a href=".src/activities/RA1/lesson_01/data/la_core_web_md-3.9.5-py3-none-any.whl">Latin model</a><br>

## Technical requirements
### Python version
This is not a requirement but this project has been exectued opn Python v3.13, so it is higly recommended exectued it on that Python version
### Libraries
- setuptools (an obsolete library but necessary for the proper execution of the ydata-profiling)
pip install setuptools
- ydata-profiling, pygwalker and pandas (pandas library is necessary for the proper execution of the ydata-profiling)
pip install ydata-profiling pygwalker pandas
### Dependencies
- pip install ipykernel spacy
- python -m spacy download es_core_news_sm
#### Download la_core_web_md-3.9.5-py3-none-any.whl into [<i><u>src/activities/RA1/lesson_01/data</u></i>] folder
Download <i>la_core_web_md-3.9.5-py3-none-any.whl</i> text file from <a href="https://huggingface.co/latincy/la_core_web_md/blob/main/la_core_web_md-3.9.5-py3-none-any.whl">https://huggingface.co/latincy/la_core_web_md/blob/main/la_core_web_md-3.9.5-py3-none-any.whl</a> for the proper scripts execution 

And finally:
- pip install src/activities/RA1/lesson_01/data/la_core_web_md-3.9.5-py3-none-any.whl
#### Download chiquito-ipsum.txt into [<i><u>src/activities/RA1/lesson_01/data</u></i>] folder
Download <i>chiquito-ipsum.txt text file</i> from <a href="https://github.com/dcueli-com/bigdata_sys/blob/develop/src/activities/RA1/lesson_01/data/chiquito-ipsum.txt">https://github.com/dcueli-com/bigdata_sys/blob/develop/src/activities/RA1/lesson_01/data/chiquito-ipsum.txt</a> for the proper scripts execution 



