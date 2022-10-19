### Informatii aprofundate
* **ActivityResultCallback**:
  * este o interfata ce contine o singura metoda **onActivityResult()**
  * **onActivityResult()** este apelata de **ActivityResultLauncher** in momentul finalizarii apelurilor **setResult()**, respectiv **finish()**. 
  * **onActivityResult()** primeste un singur parametru de intrare de tipul **ActivityResult**
  * **ActivityResult** este format din doua atribute:
    * resultCode - trebuie sa fie egal cu cel din **setResult()**; 
    * data - reprezinta intentul lansat de **ActivityResultLauncher** prin apelul metode **launch()** si in acelasi timp este preluat in activitatea secundara, imbogatit cu informatii pentru activitatea principala, iar in final trimis ca al doilea parametru al metodei **setResult()**
* **ActivityResultLauncher**:
  * este un obiect responsabil cu lansarea diferitelor actiuni pentru aducerea informatiilor intr-o activitate. Aceste actiuni pot fi:
    * *StartActivityForResult* - utilizata pentru deschiderea unei activitati secundare din cadrul aplicatiei pentru a prelua diferite informatii de la utilizator
    * *PickContact* - utilizata pentru preluarea unui contact din agenda telefonului mobil
    * *TakePicture* - utilizata pentru preluarea unei poze
    * *TakeVideo* - utilizata pentru preluarea unui video  
    * *etc*
  * apeleaza metoda **onActivityResult** din **ActivityResultCallback** cu rezultatul primit din activitatea deschisa pe baza actiunii definite
* **launch** - metoda disponibila la nivelul clasei **ActivityResultLauncher**. In cazul actiunii de tip **StartActivityForResult** primeste ca parametru de intrare Intent-ul care deschide activitatea secundara
* **setResult()** -> metoda utilizata in clasa deschisa prin apelul functiei **launch()** pentru a intoarce rezultatele asteptate de activitatea apelator. Metoda primeste doi parametri: 
  * resultCode - se marcheaza tipul de raspuns (pentru un rezultat corect se utilizeaza RESULT_OK); 
  * data - Intentul cu care s-a deschis activitatea si care contine informatiile pe care dorim sa le transmitem.
* **finish()** -> metoda utilizata pentru a finaliza ciclul de viata al unei activitati.
* **putExtra()** -> metoda disponibila la nivelul clasei Intent, fiind utilizata pentru salvarea unui obiect custom in Intent. Clasa obiectului salvat implementeaza interfata Parcelable/Serializable. 
* **getSerializableExtra()** -> metoda disponibila la nivelul clasei Intent, fiind utilizata pentru preluare unui obiect custom din Intent. Clasa obiectului preluat implementeaza interfata Serializable. Parametrul de intrare reprezinta cheia pe care s-a salvat obiectiul prin apelul metodei **putExtra()**.
* **getText()** -> metoda disponibila la nivelul componente vizuale de tip input, precum: EditText, TextInputEditText, RadioButton etc. Asigura preluarea informatiei introduse de utilizator.
* **getSelectedItem()** -> metoda disponibila la nivelul obiectelor de tip Spinner. Returneaza valoarea selectata de utilizator din lista de optiuni. 
* **getCheckedRadioButtonId()** -> metoda disponibila la nivelul obiectelor de tip RadioGroup. Returneaza id-ul RadioButton-ului din interiorul grupului care are proprietatea **checked = true**. 
* **SimpleDateFormat** -> este o clasa din Java core utilizata pentru conversia de la String la Date, respectiv de la Date la String. Aceasta primeste un format de data pe care sa-l aplice in timpul conversie. Metodele utilizate pentru conversie sunt:
   * **parse()** - utilizata pentru extragerea unui obiect Date dintr-un String. Executie se realizeaza intr-un block de try-catch, deoarece metoda arunca o exceptie ce trebuie tratata; 
   * **format()** - utilizata pentru transformarea unui obiect Date in String. 
* **Parcel** -> Container de mesaje. Este folosit pentru a transmite obiecte java intre activitati.
* **Parcelable** -> Interfata implementata de clasele java pe care dorim sa le transmitem intre activitati prin intermediul unui Parcel. Permite scrierea si citirea dintr-un Parcel. Trebuie sa implementam doua metode: **writeToParcel()**, **describeContents()**. Trebuie definit un obiect public static numit CREATOR de tipul Parcelable.Creator pentru a se realiza operatie de citire. Obiectul Creator implementeaza metoda **createFromParcel()** care realizeaza citirea. Implementarea are o singura regula, si anume ordinea de citire trebuie sa fie identica cu cea de scriere.
* **putExtra()** -> metoda disponibila la nivelul clasei Intent, fiind utilizata pentru salvarea unui obiect custom in Intent. Clasa obiectului salvat implementeaza interfata Parcelable/Serializable.
* **getParcelableExtra()** -> metoda disponibila la nivelul clasei Intent, fiind utilizata pentru preluare unui obiect custom din Intent. Clasa obiectului preluat implementeaza interfata Parcelable. Parametrul de intrare reprezinta cheia pe care s-a salvat obiectiul prin apelul metodei **putExtra()**.


### Materiale aditionale
[Tutorial StartActivityForResult - transfer de date intre activitati](https://github.com/alexandrudita/dam/wiki/Formular-de-adaugare:-transfer-de-date-intre-activitati)


![Formular Adaugare Date](https://github.com/alexandrudita/dam/blob/master/diverse/formular_adaugare.jpg)