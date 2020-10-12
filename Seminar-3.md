### Informatii aprofundate
* **startActivityForResult()** -> metoda folosita pentru a porni o activitate cu scopul de a intoarce anumite informatii procesate. Are doua date de intrare: 
  * intentul care contine activitatea destinatie; 
  * requestCode o variabila int care reprezinta un cod unic de apel fiind folosit in **onActivityResult** pentru a recunoaste sursa de informatii. Aceasta metoda se poate apela de mai multe ori in interiorul unei activitati, iar fiecare apel poate sa deschida o activitate diferita. Prin urmare, unicitatea requestCode-ul este vitala. 
* **onActivityResult()** -> metoda este suprascrisa de catre activitatea care a apelat **startActivityForResult()**. Momentul de executie al acestei metode este determinat de finalizarea apelurilor **setResult()**, respectiv **finish()**. Metoda are trei parametri, si anume: 
  * requestCode - trebuie sa fie egal cu cel din **startActivityForResult()**;
  * resultCode - trebuie sa fie egal cu cel din **setResult()**; 
  * data - trebuie sa fie diferit de null daca se doreste preluarea unor informatii. Scopul acestei metode este de a prelua datele din intent. Informatiile primite prin Intent se pierd daca nu sunt stocate (in memorie/fisiere/baza de date) pana la finalizare executiei acestei metode.
* **setResult()** -> metoda utilizata in clasa deschisa cu metoda startActivityForResult() pentru a intoarce rezultatele asteptate de activitatea apelator. Metoda primeste doi parametri: 
  * resultCode - se marcheaza tipul de raspuns (pentru un rezultat corect se utilizeaza RESULT_OK); 
  * data - Intentul cu care s-a deschis activitatea si care contine informatiile pe care dorim sa le transmitem.
* **finish()** -> metoda utilizata pentru a finaliza ciclul de viata al unei activitati.
* **Parcel** -> Container de mesaje. Este folosit pentru a transmite obiecte java intre activitati.
* **Parcelable** -> Interfata implementata de clasele java pe care dorim sa le transmitem intre activitati prin intermediul unui Parcel. Permite scrierea si citirea dintr-un Parcel. Trebuie sa implementam doua metode: **writeToParcel()**, **describeContents()**. Trebuie definit un obiect public static numit CREATOR de tipul Parcelable.Creator pentru a se realiza operatie de citire. Obiectul Creator implementeaza metoda **createFromParcel()** care realizeaza citirea. Implementarea are o singura regula, si anume ordinea de citire trebuie sa fie identica cu cea de scriere. 
* **putExtra()** -> metoda disponibila la nivelul clasei Intent, fiind utilizata pentru salvarea unui obiect custom in Intent. Clasa obiectului salvat implementeaza interfata Parcelable/Serializable. 
* **getParcelableExtra()** -> metoda disponibila la nivelul clasei Intent, fiind utilizata pentru preluare unui obiect custom din Intent. Clasa obiectului preluat implementeaza interfata Parcelable. Parametrul de intrare reprezinta cheia pe care s-a salvat obiectiul prin apelul metodei **putExtra()**.
* **getSerializableExtra()** -> metoda disponibila la nivelul clasei Intent, fiind utilizata pentru preluare unui obiect custom din Intent. Clasa obiectului preluat implementeaza interfata Serializable. Parametrul de intrare reprezinta cheia pe care s-a salvat obiectiul prin apelul metodei **putExtra()**.
* **getText()** -> metoda disponibila la nivelul componente vizuale de tip input, precum: EditText, TextInputEditText, RadioButton etc. Asigura preluarea informatiei introduse de utilizator.
* **Toast** -> Clasa Java prin intermediul careia se afiseaza mesaje temporare pe ecranul dispozitivului mobil. Pentru construirea unei instante, se utilizeaza metoda **makeText()** care are trei date de intrare:
   * Contextul aplicatiei; 
   * Id-ul resursei din strings.xml care reprezinta mesajul ce se afieaza;
   * durata de afisarea ce se masoara in milisecunde. 
   
    Pentru a afisa mesajul pe ecran se apeleaza metoda **show()**.
* **getSelectedItem()** -> metoda disponibila la nivelul obiectelor de tip Spinner. Returneaza valoarea selectata de utilizator din lista de optiuni. 
* **getCheckedRadioButtonId()** -> metoda disponibila la nivelul obiectelor de tip RadioGroup. Returneaza id-ul RadioButton-ului din interiorul grupului care are proprietatea **checked = true**. 
* **SimpleDateFormat** -> este o clasa din Java core utilizata pentru conversia de la String la Date, respectiv de la Date la String. Aceasta primeste un format de data pe care sa-l aplice in timpul conversie. Metodele utilizate pentru conversie sunt:
   * **parse()** - utilizata pentru extragerea unui obiect Date dintr-un String. Executie se realizeaza intr-un block de try-catch, deoarece metoda arunca o exceptie ce trebuie tratata; 
   * **format()** - utilizata pentru transformarea unui obiect Date in String. 
* **Paramentru in Strings.xml** -> In strings.xml se pot adauga mesaje statice cu parametru. Regula de formare a acestora este: **%<nr_parametru>$<tip_date>**, unde nr_parametru - este o valoare > 0, reprezentand pozitia parametrului din metoda **getString**; tip_date - se poate afisa s(string), i(int), d(double). Exemplu: _<string name="name_key">Buna %1$s</string>_  
* **getString** -> metoda pusa la dispozitie de pachetul core Android. Este utilizata pentru incarcarea unui text din strings.xml. Are doua implementari, prima accepta doar id-ul resursei din strings.xml, iar cea de a doua accepta pe langa id-ul resurse si un numarul variabil de paramentri care reprezinta valorile variabilelor dinamice declarate in strings.xml. Mai multe detalii gasiti [aici](https://developer.android.com/guide/topics/resources/string-resource#formatting-strings)

![Formular Adaugare Date](https://github.com/alexandrudita/dam/blob/master/diverse/formular_de_adaugare.png)