### Clase utilizate pentru realizarea operatiilor asincrone - versiunea 2 

* **Executor** -> este o clasa din pachetul Java.io responsabila cu gestionarea rularii diferitelor 
thread-uri pe care aplicatiile doresc sa le ruleze. Aceasta clasa asigura decuplarea momentului in care 
sistemul apeleaza pornirea unui thread (new Runnable(){...} sau new Thread()) si momentul efectiv in 
care acesta incepe procesarea informatiilor (apeleaza metoda run()). Prin urmare, cu ajutorul acestei 
clase se obtine o utilizare mai eficienta a resurselor sistemului de operare. Mai multe detalii 
[aici](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Executor.html)
* **Handler** -> clasa specifica aplicatiilor Android care gestioneaza o coada de mesaje de tip Runnable. 
Este utilizata pentru a transmite diferite informatii care sunt procesate pe fire de executie 
paralele catre cel principal pe care ruleaza o activitate. Aceasta clasa realizeaza o analiza a 
resurselor disponobile la nivelul sistemului de operare si decide momentul oportun cand sa trimita 
informatia dorita catre firul principal. Mai multe detalii [aici](https://developer.android.com/reference/android/os/Handler)

![AsyncTaskRunner](https://github.com/alexandrudita/dam/blob/master/diverse/AsyncTaskRunner.png)
### XML - Extensible Markup Language

XML este un model de stocare a datelor nestructurate si semi-structurate. Avantaje: extensibilitate si validitate. Tipurile de date pe care le suporta un XML sunt: numeric(int, double, float), boolean si string.

#### Elemente cheie XML: 
* **<tag_name>** -> reprezinta tag de inceput
* **</tag_name>** -> reprezinta tag de sfarsit.  

#### Clase si metode utilizate pentru parsarea XML-urilor: 
* **XmlPullParser** -> este o interfata care defineste toate metodele necesare pentru parsarea unui fisier xml primit sub forma de String/sir de biti. 
* **getEventType()** -> o metoda care returneaza tipul evenimentului citit de parsator intr-o iteratie. Este un enum cu urmatoarele valori:
  * TEXT - parsatorul a citit o valoare si nu un element specific fisierului XML
  * START_TAG - parsatorul se afla pe un tag de inceput 
  * END_TAG - parsatorul se afla pe un tag de final
  * END_DOCUMENT - parsatorul a ajuns la finalul documentului
* **next()** -> metoda avanseaza parsatorul catre urmatorul eveniment. 

Mai multe detalii despre [XmlPullParser gasiti aici](https://developer.android.com/reference/org/xmlpull/v1/XmlPullParser).