### Informatii aprofundate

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
