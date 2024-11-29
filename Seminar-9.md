### 📚 Informatii aprofundate

* **SharedPreferences** -> clasa utilizata pentru gestionarea fisierelor de preferinte. 
Aceste fisiere au structura tabelara, avand doua coloane, si anume: 
   * cheia - variabila String care reprezinta numele unei valori stocate;
   * valoare - variabila de tip String/Integer/Float/Double/Set/Boolean.

Aceste fisiere reprezinta o modalitate de stocare persistenta. 
Durata de viata este echivalenta cu existenta aplicatiei pe dispozitivul mobil. 
Obiectivele clasei SahredPreferences sunt: 
   * incarcarea in memorie a fisierelor de preferinte;
   * citirea informatiilor din fisier - cu ajutorul metodelor de tip get;
   * crearea obiectelor de tip Editor.
* **Editor** -> clasa utilizata pentru scrierea in fisierele de proprietati. 
Prezinta metode de tip put care permit scrierea in fisier.
* **getSharedPreferences** -> metoda disponibila la nivelul unei activitati. 
Asigura crearea obiectelor de tip **SharedPreferences**. Are doi parametri de intrare, si anume:
   * numele fisierului
   * modul de acces (default ar trebui utilizat MODE_PRIVATE - care permite accesul asupra fisierului 
   doar aplicatiei care l-a definit). 
* **apply** -> metoda disponibila la nivelul clasei **Editor** asigurand salvarea efectiva in
 fisierul de proprietati. 
### 📝 JSON - JavaScript Object Notation

Json este o cale de stocare a informatiile intr-o forma organizata. Json-ul poate avea structura 
omogena (reprezentare obiectelor din POO) sau neomogena. Tipurile de date pe care le suporta un Json 
sunt: numeric(int, double, float), boolean si string.

#### 🛠️ Elemente cheie JSON: 
* **{}** -> reprezentarea unui obiect. La nivel de Java se poate defini o clasa care sa contina 
atributele din interiorul acestor paranteze 
* **[]** -> reprezentarea unui vector. In Java se pot construi vectori de valori sau daca simbolul 
[ este urmat de { este vorba despre un vector/lista de obiecte.
* **:** -> Are dubla reprezentare, si anume: ce se afla in partea stanga este numele atributului, 
iar ce se afla in partea dreapta este valoarea pe care o are acel atribut. 
* **,** -> separator de atribute in cadrul unei obiect sau array.

#### 🏛️ Clase utilizate pentru parsarea JSON-urilor: 
* **JSONObject** -> clasa utilizata pentru incarcarea in memoria Java a unui obiect Json primit
 sub forma de String. In memorie este incarcat sub forma de Map. Asigura validare json-ului prin 
 verificarea existentei pe pozitiei 0 a caracterului '{'. Ofera metode de tip get pentru extragerea 
 de informatii, si anume: getString, getBoolean, getJSONObject(String var), getJSONArray(String var) etc.
* **JSONArray** -> clasa utilizata pentru incarcarea in memoria Java a unui vector Json primit 
sub forma de String. In memorie este incarcat sub forma de Map, unde cheia este de tip int, 
reprezentand indexul din vector. Asigura validarea json-ului primit prin verificarea existentei pe 
pozitiei 0 a caracterului '['. Permite extragerea unor obiect de tip JSONObject prin intermediul indexului. 

### ⚒️ XML - Extensible Markup Language

XML este un model de stocare a datelor nestructurate si semi-structurate. Avantaje: extensibilitate si validitate. Tipurile de date pe care le suporta un XML sunt: numeric(int, double, float), boolean si string.

#### 🛠️ Elemente cheie XML: 
* **<tag_name>** -> reprezinta tag de inceput
* **</tag_name>** -> reprezinta tag de sfarsit.  

#### 🏛️ Clase si metode utilizate pentru parsarea XML-urilor: 
* **XmlPullParser** -> este o interfata care defineste toate metodele necesare pentru parsarea unui fisier xml primit sub forma de String/sir de biti. 
* **getEventType()** -> o metoda care returneaza tipul evenimentului citit de parsator intr-o iteratie. Este un enum cu urmatoarele valori:
  * TEXT - parsatorul a citit o valoare si nu un element specific fisierului XML
  * START_TAG - parsatorul se afla pe un tag de inceput 
  * END_TAG - parsatorul se afla pe un tag de final
  * END_DOCUMENT - parsatorul a ajuns la finalul documentului
* **next()** -> metoda avanseaza parsatorul catre urmatorul eveniment. 

Mai multe detalii despre [XmlPullParser gasiti aici](https://developer.android.com/reference/org/xmlpull/v1/XmlPullParser).
