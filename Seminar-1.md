### Mediu de lucru
Mediul de lucru pentru dezvoltarea aplicatiilor mobile este Android Studio.
Disponibil [aici](http://developer.android.com/sdk/index.html).
### Informatii aprofundate
* **Activitate** -> unitatea de baza dintr-un proiect Android. Orice aplicatie mobila are cel putin o activitate, care trebuie sa fie Main si Launcher. O activitate este formata din doua componente: o clasa Java - responsabila cu manipularea datelor; un fisier xml - responsabil cu construirea interfetei grafice
* **res** -> folderul care contine toate resursele proiectului. Este format din layout, drawable, mipmap, values(colors.xml, styles.xml, strings.xml), menu etc.
* **layout** -> folderul care contine xml-urile corespunzatoare unei activitati
* **strings.xml** -> contine toate constantele de tip text care apar pe ecranul dispozitivului mobil. 
* **Ciclul de viata al unei activitati** -> reprezinta starile prin care o activitate trece pe parcursul unei executii. Este format din urmatoarele metode: 
  * **onCreate()** - _singura metoda obligatorie pe care o activitate trebuie sa o implementeze. Este responsabila cu atasarea fisierul xml (din layout) corespunzator clasei Java_; 
  * **onPause()/onStop()** - _se pot executa de mai multe ori. Sunt declansate in momentul in care activitatea nu se mai afla pe firul principal de executie al telefonului(ex: 
  introducem aplicatia in background). In interiorul acestor metode se realizeaza inchiderea diverselor conexiune_; 
  * **onResume()/onStart()** - _se pot executa de mai multe ori. Sunt declansate in momentul in care activitatea revine pe firul principal de executie al telefonului. 
  In interiorul acestora se refac conexiunile externe_; 
  * **onDestroy** - _se executa o singura data, in momentul in care se doreste distrugerea activitatii. Ex: se inchide aplicatia, se apeleaza metoda finish()_
* **Utilizarea resurselor** -> se realizeaza dupa urmatoarele reguli: 
  * **in fisierele xml**: 
    * '@<nume_folder>/<nume_fisier>' - pentru toate folderele mai putin 'values'; 
    * '@<nume_fisier>/<valoare_proprietate_name>' - pentru fisierele din folderul 'values'; 
    * '@id/<valoare_proprietate_android:id>' - pentru componentele vizuale care au proprietatea android:id populata.
  * **in java**: 
    * 'R.<nume_folder>.<nume_fisier>' - pentru toate folderele mai putin 'values'; 
    * 'R.<nume_fisier>.<valoare_proprietate_name>' - pentru fisierele din folderul 'values'; 
    * 'R.id.<valoare_proprietate_android:id>' - pentru componentele vizuale care au proprietatea android:id populata.
* **setContentView** -> metoda utilizata pentru atasarea unui fisier din res/layout unei clase Java 
care extinde AppCompatActivity(clasa parinte pentru marcarea unei activitati). Parametrul de intarare reprezinta calea
 catre layout (R.layout.<nume_fisier>)
* **Log** -> clasa utilizata pentru a scrie diverse mesaje in View-ul Logcat din Andriod Studio. 
Aceste mesaje sunt utile pentru debug.  
* **Bundle** -> clasa container responsabila cu stocarea difertelor informatii 
ce se doresc a se transmite intre activitati sau de la o activitate catre un fragment.
Aceasta clasa dispune de metode de tipul cheie-valoare a caror denumire incepe cu 
'put'. Metoda **onCreate()** prezinta un paramentru de intrare de tip Bundle, 
denumit onSavedInstanceState fiind utilizat in salvarea starii unei activitati.
Daca valoarea parametrului **onSavedInstanceState** este null atunci utilizatorul 
a intrat prima data in activitatea respectiva. 

#### Salvarea/restaurarea starii unei activitati

Salvarea starii unei activitati este gestionata in mod automat de catre sistemul de operare Android 
prin intermediul obiectul savedInstanceState de tip Bundle, primit ca parametru de intrare de catre metoda onCreate. 
Scopul acestei salvari este de a pastra pe ecranul dispozitivului mobil informatiile introduse de utilizator 
atunci cand acesta executa anumite operatii precum: rotirea dispozitivului mobil, introducerea in backgroud a 
aplicatiei etc. 

Cu toate acestea exista cateva situatii in care salvarea automata nu functioneaza cum ar fi popularea componentelor
vizuale de tip TextView cu informatii dinamice incarcate in urma unor actiune la runtime. In aceste situatii 
ar trebui sa se suprascrie urmatoarele metode: 
* **onSaveInstanceState** -> are ca parametru de intrare un obiect de tip Bundle utilizat pentru stocarea informatiilor
pe care dorim sa le pastram. Prin urmare, scopul acestei metode este de a salva in memoria RAM informatiile 
utile pentru operatia de restuarare 
* **onRestoreInstanceState** -> are ca parametru de intrare acelasi obiect de tip Bundle utilizat in metoda
**onSaveInstanceState** pentru stocare si primit de catre metoda **onCreate**. Scopul acestei metode este de a 
citi informatiile din Bundle si de a le repozitiona pe componentele vizuale corespunzatoare. 

In urmatoarele link-uri sunt prezentate mecanismele pentru salvarea/restaurarea starii unei activitati:

* https://developer.android.com/guide/components/activities/activity-lifecycle
* https://medium.com/@doyouseeitmyway/save-and-restore-instance-state-made-easy-cf6f175f54b0

![Ierarhia clasei R ](https://github.com/alexandrudita/dam/blob/master/diverse/Ierarhie%20clasa%20R.jpeg)