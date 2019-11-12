### Json - JavaScript Object Notation

Json este o cale de stocare a informatiile intr-o forma organizata. Json-ul poate avea structura omogena(reprezentare obiectelor din POO) sau neomogena. Tipurile de date pe care le suporta un Json sunt: numeric(int, double, float), boolean si string.

#### Elemente cheie: 
* **{}** -> reprezentarea unui obiect. La nivel de Java se poate defini o clasa care sa contina atributele din interiorul acestor paranteze 
* **[]** -> reprezentarea unui vector. In Java se pot construi vectori de valori sau daca simbolul [ este urmat de { este vorba despre un vector/lista de obiecte.
* **:** -> Are dubla reprezentare, si anume: ce se afla in partea stanga este numele atributului, iar ce se afla in partea dreapta este valoarea pe care o are acel atribut. 
* **,** -> separator de atribute in cadrul unei obiect sau array.

#### Alte informatii: 

* **AsyncTask** -> este o clasa abstracta de tip template. Este utilizata pentru realizarea unor procesarii pe un alt fir de executie, paralel cu cel al aplicatiei. Ofera o serie de metoda care asigura preluarea informatiilor pe acest fir separat de executie si trimiterea lor catre firul principal. Pornirea unui fir de executie cu ajutorul clasei AsynTask se realizeaza prin apelul metodei **execute**. Este o clasa template fiind formata din: Params - reprezinta tipul paramtrului de intrare a metodelor **execute()** si **doInBackground**; Progress - este utilizata in **onProgress** pentru afisarea duratei de executie a threadului; Result - este tipul de date pe care **doInBackground** il returneaza si pe care **onPostExecute** il primeste ca parametru de intrare. Mai multe detalii [aici](https://developer.android.com/reference/android/os/AsyncTask).

* **doInBackground()** -> metoda ce apartine de AsyncTask. Este responsabila cu procesarea informatiilor, in cazul conexiunii prin retea in cadrul acestei metode se descarcarea datelor din locatia dorita. Aceasta metoda se executa tot timpul pe firul secundar de executie, deschis de AsyncTask si nu pe cel principal in care ruleaza activatatea/fragmentul aplicatiei. Rezultatul executiei acestei metode este trimis ca parametru de intrare catre **onPostExecute**. 

* **onPostExecute()** -> metoda ce apartine de AsyncTask. Se recomanda implementarea acesteia in cadrul claselor de tip Activity/Fragment/Adapter  care se executie sincron pe firul principal al aplicatiei. Primeste ca parametru de intrare ceea ce returneaza **doInBackground**. Aceasta metoda este responsabila cu pasarea informatiilor, procesate pe un alt fir de executie, pe cel principal fara blocarea aplicatiei. Apelul acestei metode este realizat implicit de catre instanta AsyncTask, in momentul in care se finalizeaza executia metoda **doInBackground**.

* **onPreExecute()** -> metoda ce apartine de AsynTask. Este apelata automat de catre aceasta clasa inainte de executie metodei **doInBackground**.

* **onProgress()** -> metoda ce apartine de AsyncTask. Este utilizata pe parcursul executiei metodei **doInBackground** pentru implementarea unor mecanisme de verificare a progresului realizat in cadrul procesarii.

* **URL** -> clasa utilizata pentru validarea unui url si pentru obtinerea unei conexiuni.

* **HttpURLConnection** -> reprezinta o conexiune cu o anumita adresa URL. Asigura preluarea informatiilor din locatia dorita.

* **InputStream** -> clasa utilizata pentru preluare unor bucati de informatii dintr-o anumita locatie.

* **InputStreamReader** -> asigura impartirea unui **InputStream** in unitati mai mici de procesare.

* **BufferedReader** -> utilizarea pentru impartirea unui **InputStreamReader** in unitati mici, astfel incat sa se evite aparitia erorilor de tip TimeOut sau OutOfMemory. 