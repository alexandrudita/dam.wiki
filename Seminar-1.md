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
* **Toast** -> Clasa Java prin intermediul careia se afiseaza mesaje temporare pe ecranul dispozitivului mobil. Pentru construirea unei instante, se utilizeaza metoda **makeText()** care are trei date de intrare:
   * Contextul aplicatiei; 
   * Id-ul resursei din strings.xml care reprezinta mesajul ce se afieaza;
   * durata de afisarea ce se masoara in milisecunde. 
   
    Pentru a afisa mesajul pe ecran se apeleaza metoda **show()**.  
* **MenuInflater** - clasa utilitara care asigura asocierea dintre un obiect Java de tip Menu cu xml-ul corespunzator din res/menu. Metoda utilizata inflate, care primeste calea catre fisierul xml si instanta Java de tip Menu.

Verificati tutorialul pentru adaugarea meniului clasic din sectiunea [How to](https://github.com/alexandrudita/dam/wiki#how-to)

![Ierarhia clasei R ](https://github.com/alexandrudita/dam/blob/master/diverse/Ierarhie%20clasa%20R.jpeg)