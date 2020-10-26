### Informatii aprofundate

* **Bundle** -> clasa container responsabila cu stocarea difertelor informatii ce se doresc 
a se transmite intre activitati sau de la o activitate catre un fragment. 
Din punct de vedere tehnic are aceeasi structura ca un Map. 
Aceasta clasa dispune de metode de tipul cheie-valoare a caror denumire incepe cu 'put'.
 Metoda **onCreate()** prezinta un paramentru de intrare de tip Bundle, 
 denumit onSavedInstanceState fiind utilizat in salvarea starii unei activitati. 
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
* **setArguments()** -> metoda disponibila la nivelul clasei **Fragment**. Asigura transferul de informatii 
de la o activitate catre fragment. Prezinta un singur parametru de intrare de tip Bundle. 