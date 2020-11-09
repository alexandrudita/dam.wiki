### Clase utilizate pentru realizarea operatiilor asincrone

* **Executor** -> este o clasa din pachetul Java.io responsabila cu gestionarea rularii diferitelor 
thread-uri pe care aplicatiile doresc sa le ruleze. Aceasta clasa asigura decuplarea momentului in care 
sistemul apeleaza pornirea unui thread (new Runnable(){...} sau new Thread()) si momentul efectiv in 
care acesta incepe sa procesarea informatiilor (apeleaza metoda run()). Prin urmare, cu ajutorul acestei 
clase se obtine o utilizare mai eficienta a resurselor sistemului de operare. Mai multe detalii 
[aici](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Executor.html)
* **Handler** -> clasa specifica aplicatiilor Android care gestioneaza o coada de mesaje de tip Runnable. 
Este utilizata pentru a transmite diferite informatii care sunt procesate pe fire de executie 
paralele catre cel principal pe care ruleaza o activitate. Aceasta clasa realizeaza o analiza a 
resurselor disponobile la nivelul sistemului de operare si decide momentul oportun cand sa trimita 
informatia dorita catre firul principal. Mai multe detalii [aici](https://developer.android.com/reference/android/os/Handler)

![AsyncTaskRunner](https://github.com/alexandrudita/dam/blob/master/diverse/AsyncTaskRunner.png)

### Clase utilizate pentru conexiunea la retea

* **URL** -> clasa utilizata pentru validarea unui url si pentru obtinerea unei conexiuni.
* **HttpURLConnection** -> reprezinta o conexiune cu o anumita adresa URL. Asigura preluarea informatiilor din locatia dorita.
* **InputStream** -> clasa utilizata pentru preluare unor bucati de informatii dintr-o anumita locatie.
* **InputStreamReader** -> asigura impartirea unui **InputStream** in unitati mai mici de procesare.
* **BufferedReader** -> utilizarea pentru impartirea unui **InputStreamReader** in unitati mici, 
astfel incat sa se evite aparitia erorilor de tip TimeOut sau OutOfMemory. 

### JSON - JavaScript Object Notation

Json este o cale de stocare a informatiile intr-o forma organizata. Json-ul poate avea structura 
omogena (reprezentare obiectelor din POO) sau neomogena. Tipurile de date pe care le suporta un Json 
sunt: numeric(int, double, float), boolean si string.

#### Elemente cheie JSON: 
* **{}** -> reprezentarea unui obiect. La nivel de Java se poate defini o clasa care sa contina 
atributele din interiorul acestor paranteze 
* **[]** -> reprezentarea unui vector. In Java se pot construi vectori de valori sau daca simbolul 
[ este urmat de { este vorba despre un vector/lista de obiecte.
* **:** -> Are dubla reprezentare, si anume: ce se afla in partea stanga este numele atributului, 
iar ce se afla in partea dreapta este valoarea pe care o are acel atribut. 
* **,** -> separator de atribute in cadrul unei obiect sau array.

#### Clase utilizate pentru parsarea JSON-urilor: 
* **JSONObject** -> clasa utilizata pentru incarcarea in memoria Java a unui obiect Json primit
 sub forma de String. In memorie este incarcat sub forma de Map. Asigura validare json-ului prin 
 verificarea existentei pe pozitiei 0 a caracterului '{'. Ofera metode de tip get pentru extragerea 
 de informatii, si anume: getString, getBoolean, getJSONObject(String var), getJSONArray(String var) etc.
* **JSONArray** -> clasa utilizata pentru incarcarea in memoria Java a unui vector Json primit 
sub forma de String. In memorie este incarcat sub forma de Map, unde cheia este de tip int, 
reprezentand indexul din vector. Asigura validarea json-ului primit prin verificarea existentei pe 
pozitiei 0 a caracterului '['. Permite extragerea unor obiect de tip JSONObject prin intermediul indexului. 