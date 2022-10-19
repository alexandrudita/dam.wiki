### Tipuri Layout utilizate
1. DrawerLayout -> utilizat pentru desenul meniurilor navigabile.  
Mai multe detalii [aici](https://developer.android.com/reference/android/support/v4/widget/DrawerLayout)

2. FrameLayout -> afiseaza o singura componenta in ecran. Este utilizat in special pentru afiseaza fragmentelor.
Mai multe detalii [aici](https://developer.android.com/reference/android/widget/FrameLayout)

### Alte elemente
* **menu** -> folderul care contine xml-urile coresponzatoare unui meniu
* **Toolbar** -> clasa Java corespunzatoarea componentei vizuale <Toolbar>. Reprezinta bara de actiune dintr-o aplicatie mobila.
* **setSupportActionBar()** -> metoda ce apartine de AppCompatActivity. Este utilizata pentru a atasa unei activitati un obiect de tipul Toolbar. La nivel vizual, apare bara de actiune. Are un singur parametru de intrare de tip Toolbar
* **DrawerLayout** -> clasa Java corespunzatoare containerului DrawerLayout. Este utilizata pentru construirea meniul navigabil si manipularea evenimentelor acestuia. 
* **ActionBarDrawerToggle** -> clasa Java avand urmatoarele responsabilitati: 
  * asigura asocierea dintre Toolbar(bara de actiune) si DrawerLayout(meniul lateral); 
  * afiseaza pe ecran in partea stanga-sus un burger menu, iar prin apasarea acestuia este realizata actiunea de deschidere/inchidere a meniului lateral. Constructorul clasei primeste o instanta de tip Activity, un DrawerLayout, un Toolbar si doua id-uri din strings.xml care ar trebui sa aibe urmatoarele denumiri: navigation_drawer_open, navigation_drawer_close(acestea reprezinta cele doua stari in care se poate afla ActionBarDrawerToggle). Daca cele doua id-uri nu sunt prezenta in strings.xml ar trebui adaugate. 
* **syncState()** -> metoda de la nivelul ActionBarDrawerToggle. Asigura sincronizarea starii instantei apelate.
* **<NavigationView>** -> componenta vizuala utilizata pentru implementarea meniului lateral. Container de care apartine este DrawerLayout. Este formata din doua elemente: 
  * _**header**_ - reprezinta partea superioara din meniu. Proprietate utilizata  'app:headerLayout' - valoarea acesteia fiind un fiser xml din res/layout; 
  * _**menu**_ - reprezinta optiunile meniului lateral. Proprietate utilizata 'app:menu' - valoarea acesteia fiind un fisier xml din res/menu. 
* **NavigationView** -> clasa Java corespunzatoare componentei vizuale <NavigationView> reprezentand meniul lateral. In Java este utilizata pentru a interactiona cu optiunile meniului lateral.
* **OnNavigationItemSelectedListener** -> Interfata ce apartine clasei NavigationView fiind responsabila cu interceptarea momentului in care una din optiunile meniului lateral este apasata.
* **onCreateOptionsMenu** - metoda implementata intr-o activitate pentru astarea unui meniu. Parametru de intrare obiect Menu(clasa Java de tip resursa corespunzatoare fisierului xml din res/menu).
* **MenuInflater** - clasa utilitara care asigura asocierea dintre un obiect Java de tip Menu cu xml-ul corespunzator din res/menu. Metoda utilizata inflate, care primeste calea catre fisierul xml si instanta Java de tip Menu.
* **Parametru in Strings.xml** -> In strings.xml se pot adauga mesaje statice cu parametru. Regula de formare a acestora este: **%<nr_parametru>$<tip_date>**, unde nr_parametru - este o valoare > 0, reprezentand pozitia parametrului din metoda **getString**; tip_date - se poate afisa s(string), i(int), d(double). Exemplu: _<string name="name_key">Buna %1$s</string>_  
* **getString** -> metoda pusa la dispozitie de pachetul core Android. Este utilizata pentru incarcarea unui text din strings.xml. Are doua implementari, prima accepta doar id-ul resursei din strings.xml, iar cea de a doua accepta pe langa id-ul resurse si un numarul variabil de parametri care reprezinta valorile variabilelor dinamice declarate in strings.xml. Mai multe detalii gasiti [aici](https://developer.android.com/guide/topics/resources/string-resource#formatting-strings) 

#### Tutoriale pentru adaugarea meniurilor 
* [Adaugarea unui meniu clasic intr-o activitate](https://github.com/alexandrudita/dam/wiki/Tutorial---Adaugarea-unui-meniu-clasic-intr-o-activitate)
* [Crearea unei aplicatii cu meniu navigabil (NavigationDrawer)](https://github.com/alexandrudita/dam/wiki/Tutorial:-Crearea-unei-aplicatii-cu-meniu-navigabil-(NavigationDrawer))