### Site
Adresa oficiala a cursului este [pdm.ase.ro](http://www.pdm.ase.ro). In sectiunea "Avizier" apar toate informatiile legate de proiect sau de examen. 
### Mediu de lucru
Mediul de lucru pentru dezvoltarea aplicatiilor mobile este Android Studio.
Disponibil [aici](http://developer.android.com/sdk/index.html).
### Elemente vizuale aprofundate
* Activitate -> unitatea de baza dintr-un proiect Android. Orice aplicatie mobila are cel putin o activitate, care trebuie sa fie Main si Launcher. O activitate este formata din doua componente: o clasa Java - responsabila cu manipularea datelor, respectiv un fisier xml - responsabil cu construirea interfetei grafice
* res -> folderul care contine toate resursele proiectului. Este format din layout, drawable, mipmap, values(colors.xml, styles.xml, strings.xml), menu etc.
* layout -> folderul care contine xml-urile corespunzatoare unei activitati
* strings.xml -> contine toate constantele de tip text care apar pe ecranul dispozitivului mobil. 
* menu -> folderul care contine xml-urile coresponzatoare unui meniu
* Ciclul de viata al unei activitati -> reprezinta starile prin care o activitate trece pe parcursul unei executii. Este format din urmatoarele metode: **onCreate()** - _singura metoda obligatorie pe care o activitate trebuie sa o implementeze. Este responsabila cu atasarea fisierul xml (din layout) corespunzator clasei Java_; **onPause()/onStop()** - _se pot executa de mai multe ori. Sunt declansate in momentul in care activitatea nu se mai afla pe firul principal de executie al telefonului(ex: introducem aplicatia in background). In interiorul acestor metode se realizeaza inchiderea diverselor conexiune_; **onResume()/onStart()** - _se pot executa de mai multe ori. Sunt declansate in momentul in care activitatea revine pe firul principal de executie al telefonului. In interiorul acestora se refac conexiunele externe_; **onDestroy** - _se executa o singura data, in momentul in care se doreste distrugerea activitatii. Ex: se inchide aplicatia, se apeleaza metoda finish()_
* Utilizarea resurselor -> se realizeaza dupa urmatoarele reguli: **in fisierele xml**: 1.'@<nume_folder>/<nume_fisier>' - pentru toate folderele mai putin 'values'; 2.'@<nume_fisier>/<valoare_proprietate_name>' - pentru fisierele din folderul 'values'; 3. '@id/<valoare_proprietate_android:id>' - pentru componentele vizuale care au proprietatea android:id populata.
**in java**: 1.'R.<nume_folder>.<nume_fisier>' - pentru toate folderele mai putin 'values'; 2.'R.<nume_fisier>.<valoare_proprietate_name>' - pentru fisierele din folderul 'values'; 3. 'R.id.<valoare_proprietate_android:id>' - pentru componentele vizuale care au proprietatea android:id populata.
* setContentView -> metoda utilizata pentru atasarea unui fisier din res/layout unei clase Java care extinde AppCompatActivity(clasa parinte pentru marcarea unei activitati). Parametru de intarare calea catre layout (R.layout.<nume_fisier>)
* onCreateOptionsMenu - metoda implementata intr-o activitate pentru astarea unui meniu. Parametru de intrare obiect Menu(clasa Java de tip resursa corespunzatoare fisierului xml din res/menu).
* MenuInflater - clasa utilitara care asigura asocierea dintre un obiect Java de tip Menu cu xml-ul corespunzator din res/menu. Metoda utilizata inflate, care primeste calea catre fisierul xml si instanta Java de tip Menu.
### Adaugarea unui meniu la nivelul unei activitati
1. Click dreapta pe folder-ul res -> New -> Android Resource Directory -> Resource type: menu
2. Click dreapta pe folderul menu(aflat in res) -> New -> Menu resource file -> in File name introduceti numele fisierului
3. In fisierul creat anterior adaugati item-urile dorite.
4. In clasa Java asociata activitatii se suprascrie metoda onCreateOptionsMenu (CTRL+O pentru cautarea metodei si suprascrierea ei in clasa)
5. In onCreateOptionsMenu: getMenuInflate().inflate(<calea catre fisierul din res/menu>, menu);
