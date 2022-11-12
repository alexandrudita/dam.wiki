### Clase utilizate pentru realizarea operatiilor asincrone

* **Handler** -> clasa specifica aplicatiilor Android care gestioneaza o coada de mesaje de tip Runnable. 
Este utilizata pentru a transmite diferite informatii care sunt procesate pe fire de executie 
paralele catre cel principal pe care ruleaza o activitate. Aceasta clasa realizeaza o analiza a 
resurselor disponobile la nivelul sistemului de operare si decide momentul oportun cand sa trimita 
informatia dorita catre firul principal. Mai multe detalii [aici](https://developer.android.com/reference/android/os/Handler)

![Thread - Procesare asincrona](https://github.com/alexandrudita/dam/blob/master/diverse/procesare_asincrona_thread.png)

### Clase utilizate pentru conexiunea la retea

* **URL** -> clasa utilizata pentru validarea unui url si pentru obtinerea unei conexiuni.
* **HttpURLConnection** -> reprezinta o conexiune cu o anumita adresa URL. Asigura preluarea informatiilor din locatia dorita.
* **InputStream** -> clasa utilizata pentru preluare unor bucati de informatii dintr-o anumita locatie.
* **InputStreamReader** -> asigura impartirea unui **InputStream** in unitati mai mici de procesare.
* **BufferedReader** -> utilizarea pentru impartirea unui **InputStreamReader** in unitati mici, 
astfel incat sa se evite aparitia erorilor de tip TimeOut sau OutOfMemory. 

#### Preluare informatii din retea
![Preluare informatii din retea](https://github.com/alexandrudita/dam/blob/master/diverse/preluare_informatii_din_retea.jpg)
