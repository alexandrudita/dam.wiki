### Informatii aprofundate

* **JSONObject** -> clasa utilizata pentru incarcarea in memoria Java a unui obiect Json primit sub forma de String. In memorie este incarcat sub forma de Map. Asigura validare json-ului primit utilizat prin verificarea existentei pe pozitiei 0 a caracterului '{'. Ofera metode de tip get pentru extragerea informatii, si anume: getString, getBoolean, getJSONObject(String var), getJSONArray(String var) etc.

* **JSONArray** -> clasa utilizata pentru incarcarea in memoria Java a unui vector Json primit sub forma de String. In memorie este incarcat sub forma de Map, unde cheia este de tip int, reprezentand indexul din vector. Asigura validare json-ului primit utilizat prin verificarea existentei pe pozitiei 0 a caracterului '['. Permite extragerea unor obiect de tip JSONObject prin intermediul indexului. 

* **SharedPreferences** -> clasa utilizata pentru gestionarea fisierelor de preferinte. Aceste fisiere au structura tabelara, avand doua coloane, si anume: cheia - variabila String care reprezinta numele unei valori stocate; valoare - variabila de tip String/Integer/Float/Double/Set/Boolean. Aceste fisiere asigura prima forma de stocare persistenta. Durata de viata este echivalenta cu existenta aplicatiei pe dispozitivul mobil. Obiectivele clasei SahredPreferences sunt: incarcarea in memorie a fisierelor de preferinte, citirea informatiilor din fisier - cu ajutorul metodelor de tip get, instantierea obiectelor de tip Editor.
 
* **Editor** -> clasa utilizata pentru scrierea in fisierele de proprietati. Prezinta metode de tip put, care permita scrierea in fisier.

* **getSharedPreferences** -> metoda disponibila la nivelul unei activitati. Asigura instantierea obiectelor de tip **SharedPreferences**. Are doi parametri de intrare, si anume: numele fisierului, modul de acces(default ar trebui utilizat MODE_PRIVATE - care permite accesul asupra fisierului doar aplicatiei care l-a definit). 

* **apply** -> metoda disponibila la nivelul clasei **Editor**, asigurand salvarea efectiva in fisierul de proprietati. 
