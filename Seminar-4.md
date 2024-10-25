### 📔 Tipuri Layout utilizate
1. DrawerLayout -> utilizat pentru desenul meniurilor navigabile.  
Mai multe detalii [aici](https://developer.android.com/reference/android/support/v4/widget/DrawerLayout)

2. FrameLayout -> afiseaza o singura componenta in ecran. Este utilizat in special pentru afiseaza fragmentelor.
Mai multe detalii [aici](https://developer.android.com/reference/android/widget/FrameLayout)

### 📚 Informatii aprofundate
* **Fragment** -> reprezinta o parte reutilizabila dintr-o interfata. Fragmentul este asemanator unei 
activitati fiind compus din: o clasa Java - ce extinde _Fragment_; un fisier xm - ce se regaseste in res/layout reprezentand interfata fragmentului.
Prezinta ciclu de viata propriu, dar este dependent de cel al activitatii in care este folosit. 
Prin urmare, un fragment nu se poate utiliza decat in interiorul unei activitati. 
Metodele ciclului de viata sunt: 
   * onAttach() - este apelata in momentul in care fragmentul este atasat unei activitati; 
   * onCreate() - crearea in memorie a clasei Java; 
   * onCreateView() - ataseaza clasei Java de tip Fragment fisierul xml corespunzator;
   * onStop() - la fel ca la activitati; 
   * onPause() - la fel ca la activitati; 
   * onResume() - la fel ca la activitati; 
   * onStart() - la fel ca la activitati; 
   * onDestroyView() - asigura eliminarea legaturii dintre clasa Java de tip Fragment si xml-ul corespunzator;
   * onDestroy() - distruge clasa Java de tip Fragment; 
   * onDetach() - este apelata atunci cand fragmentul nu mai este legat de o activitate. 

O activitate poate utiliza fragmente daca contina o componenta vizuala de tip FrameLayout.
 De asemenea, in cadrul unei activitati se pot adauga mai multe fragmente in paralel, conditia 
 fiind sa existe cate un FrameLayout pentru fiecare dintre ele. Avantajul obtinut prin utilizarea 
 fragmentelor este incarcarea unui continut dinamic intr-o activitate/activitati. 
 Mai multe detalii [aic](https://developer.android.com/reference/android/app/Fragment).
* **FragmentManager** -> clasa utilitara folosita pentru adaugarea unui fragment in cadrul unei activitati.
* **beginTransaction()** -> metoda disponibila la nivelul clasei **FragmentManager**. 
Apelul acesteia sepcifica activitatii ca urmeaza sa i se ataseze un fragment. 
* **replace()** -> metoda disponibila la nivelul clasei **FragmentManager**. 
Apelul acesteia asigura inlocuirea componentei <FrameLayout> cu continutul unui fragment. 
Prezinta doua date de intrare, si anume: 
   * id-ul componentei <FrameLayout> din cadrul activitatii pe care dorim sa o inlocuim, 
   * instanta fragmentului. 
* **commit()** -> metoda disponibila la nivelul clasei **FragmentManager**. 
Apelul acesteia asigura afisarea fragmentului pe ecranul dispozitivului mobil.

### 🔨 Alte elemente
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

#### 🎥 Tutorial pentru adaugarea meniului navigabil lateral
* [Crearea unei aplicatii cu meniu navigabil (NavigationDrawer)](https://github.com/alexandrudita/dam/wiki/Tutorial-%E2%80%90-Crearea-unei-aplicatii-cu-meniu-nevigabil-NavigationDrawer)