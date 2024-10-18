### 📚 Informatii aprofundate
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
* **getText()** -> metoda disponibila la nivelul componente vizuale de tip input, precum: EditText, TextInputEditText, RadioButton etc. Asigura preluarea informatiei introduse de utilizator.
* **SimpleDateFormat** -> este o clasa din Java core utilizata pentru conversia de la String la Date, respectiv de la Date la String. Aceasta primeste un format de data pe care sa-l aplice in timpul conversie. Metodele utilizate pentru conversie sunt:
   * **parse()** - utilizata pentru extragerea unui obiect Date dintr-un String. Executie se realizeaza intr-un block de try-catch, deoarece metoda arunca o exceptie ce trebuie tratata; 
   * **format()** - utilizata pentru transformarea unui obiect Date in String. 
* **Toast** -> Clasa Java prin intermediul careia se afiseaza mesaje temporare pe ecranul dispozitivului mobil. Pentru construirea unei instante, se utilizeaza metoda **makeText()** care are trei date de intrare:
   * Contextul aplicatiei; 
   * Id-ul resursei din strings.xml care reprezinta mesajul ce se afieaza;
   * durata de afisarea ce se masoara in milisecunde. 
* **string-array** -> tag utilizat pentru definirea unui vector static in res/values/strings.xml
* **findViewById()** -> metoda ce apartine de AppCompatActivity. Este responsabila cu instantierea unui obiect Java de tipul componentelor vizuale cu corespondentul din layout(fisiere xml). Are un singur parametru de intrare de tip int, care reprezinta id-ul widget-ului(valoarea proprietatii android:id din xml)
* **getApplicationContext** -> metoda ce apartine clasei AppCompatActivity, fiind utilizata pentru obtinerea contextului aplicatiei mobile. Contextul reprezinta mediul de care se leaga toate componentele vizuale si activitatile. Fiecare solutie mobila are un context definit, astfel incat sistemul de operare Android sa stie ce informatii incarca in ecranul utilizatorului intr-un anumit moment de timp. 
* **setOnClickListener** -> metoda ce apartine unor componente, precum: Button sau FloatingActionButton. Este declansata in momentul in care utilizatorul apasa pe componenta vizuala. Primeste ca parametru de intrare o instanta a unei clasei ce trebuie sa implementeze interfata View.OnclickListener. In momentul in care se implementeaza aceasta interfata este obligatoriu suprscrierea metodei onClick. In interiorul acesteia se adauga codul care e doreste sa se execute in momentul declansarii acestui eveniment.
* **Intent** -> este o clasa care permite deschiderea unei activitati din interiorul alteia. De asemenea, este utilizata pentru transmiterea diferitelor tipuri de date intre activitati. Permite transferul atat a tipurilor primitive - int, long, double, String, cat si a clasele custom - acestea trebuie sa implementeze Serializable sau Parcelable. Constructorul clasei primeste Contextul aplicatiei si class type-ul activitatii pe care o deschidem. 

### 👓 Componente vizuale:
* **RadioGroup** -> container special utilizat pentru gazduirea mai multor RadioButton-uri. Are aceleasi proprietati ca LinearLayout. Acesta asigura crearea unui context special pentru RadioButton-urile din interiorul sau, asigurand alegerea unei singure optiuni dintr-un set. 

   Mai multe detalii [aici](https://developer.android.com/reference/android/widget/RadioGroup)
* **RadioButton** -> O componenta vizuala ce are proprietatea checked pentru a stoca raspunsul utilizatorului. 

   Mai multe detalii [aici](https://developer.android.com/guide/topics/ui/controls/radiobutton)

![Formular Adaugare Date](https://github.com/alexandrudita/dam/blob/master/diverse/formular_adaugare.jpg)