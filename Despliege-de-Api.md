para el despliege de la api , se requieren las siguientes librerias:

-djangorestframework
-django
-pandas
-nltk
-scikit-learn
-joblib
-contractions
-scipy
-numpy

Si no se va a correr en un entorno con las librerias ya existentes como anaconda se recomienda correr los siguientes comandos en la terminal:
python -m nltk.downloader all (imporante para que se puedan visualizar las funciones de predicion del modelo que creamos, dentro del front)

-pip install Django
-pip install djangorestframework
-pip install pandas
-pip install nltk
-pip install joblib
-pip install contractions
-pip install numpy
-pip install scipy
-pip install scikit-learn

Luego de confirmar que esten todo correcto , puede correr el api ubicandose en la carpeta donde lo tenga y ejecutando en terminal el comando :

python manage.py runserver