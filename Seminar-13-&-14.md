### 📚 Informatii aprofundate

* **FirebaseDatabase**-> clasa utilizata pentru realizarea unei conexiune intre aplicatia mobila si
 baza de date din Firebase. Obtinerea unei astfel de instante se face prin apelul urmator: `FirebaseDatabase.getInstance();`
* **DatabaseReference** -> este asemanatoarea cu @Dao din Room. Asigura conexiunea catre un nod 
parinte din baza de date. Prin intermediul acestei instante se realizeaza toate operatiile de tip 
CRUD din Firebase. 
* **getReference()** -> metoda disponibila la nivelul clasei **FirebaseDatabase**, avand rolul de a 
initializa un obiect de tipul **DatabaseReference**. Are un singur parametru de intrare de tip String 
care reprezinta numele nodului pe care se doreste a se efectua diverse operatii.
* **push()** -> metoda disponibila la nivelul clasei **DatabaseReference**, avand rolul de a genera 
un nod nou si de a-l adauga in instanta de tip **DatabaseReference**(cunoscuta ca root). Prin intermediul
 acestei metode se asigura efectuarea unei operatii asemanatoare cu insertul dintr-o baza de date ralationala.
* **getKey()** -> metoda utilizata pentru preluarea valorii introduse intr-un root prin apelul in
 prealabil a metodei **push()**
* **setValue()** -> metoda utilizata pentru realizarea operatiei de tip update dintr-o baza de date 
relationala. Asigura trimiterea informatiilor intr-un nod. Deobicei este utilizata in combinatie cu 
apelul metodei **child()** pentru a adauga informatiile respective la nivelul unui nod generat prin 
intermediul metodei **push()**. Daca nu se realizeaza aceasta inlantuire, informatiile introduse prin 
apelul metodei **setValue** se vor adauga direct in nodul parinte. Aceasta metoda are un singur 
parametru de intrare de tip Object. 
* **getValue()** -> este inversul metodei **setValue()**, asigurand conversia de la un nod Firebase 
catre o instanta Java. Metoda apartine clasei **DataSnapshot** si are un singur parametru de intrare 
care reprezinta tipul obiectului Java(.class) in care se doreste deserializarea informatiilor. Clasa 
Java trebuie sa contina un constructor fara parametri, getter si setter. Metoda **getValue** se 
bazeaza pe reflaction pentru construirea obiectelor. 
* **removeValue()** -> este utilizata pentru stergerea unui nod. Cel mai des, aceasta este utilizata 
in combinatie cu **child()** astfel incat sa se asigure stergerea unui singur nod din root. Daca 
este apelata la nivelul root-ului atunci se vor sterge toate nodurile pe care acesta le are. 
* **child()**-> metoda disponibila la nivelul clasei **DatabaseReference**, asigurand returnarea 
unui nod copil din interiorul nodului parinte. Tipul nodului returnat este **DatabaseReference**. 
In Firebase apelul metodei **child** este echivalentul conditie _where id=<value>_ din bazele de date 
relationale. Metoda are un singur parametru de intrare de tip String care reprezinta denumirea nodului.
* **addValueEventListener()** -> disponobila la nivelul clasei **DatabaseReference**, asigurand notificarea
 aplicatiei mobile in momentul in care apar modificari (CRUD) asupra bazei de date din Firebase. 
 Metoda se poate adauga la nivelul unui copil sau la nivelul parintelui. Daca evenimentul este adaugat 
 la nivelul parintelui, atunci orice modificare a unui copil este apelat acest eveniment. Daca 
 **addValueEventListener** este atasat atat la nivelul parintelui cat si al unui copil, atunci cand 
 asupra copilului este efectuata o modificare ambele evenimente se vor declansa. Prin urmare, se 
 recomanda a se evita adaugarea acestui eveniment asupra nodurilor de tip copil daca este pus la 
 nivelul parintelui. 
* **removeEventListener()** -> are aceleasi proprietati precum **addValueEventListener**, dar se 
declanseaza in momentul apelului metodei **removeValue()**
* **DataSnapshot** -> aceasta clasa este utilizata pentru realizarea conversie de la JSON-ul din 
Firebase la obiecte Java. Este preluat prin intermediul evenimentelor **addValueEventListener**, 
respectiv **removeEventListener**

### 🏗️ Firebase Realtime Database Gradle dependencies 
#### 📑 Catalog Versions - [Versions] 
```
gs = "4.4.2"
firebaseVersion = "33.7.0"
```
#### 🔌 Catalog Versions - [Plugins]
```
google-services = { id = "com.google.gms.google-services", version.ref = "gs" }
```
#### 🔖 Catalog Versions - [Libraries]
```
firebase-bom = { group = "com.google.firebase", name = "firebase-bom", version.ref = "firebaseVersion" }
firebase-database = { group = "com.google.firebase", name = "firebase-database" }
firebase-analytics = { group = "com.google.firebase", name = "firebase-analytics" }
```
#### 🔌 build.gradle (Module:app) - plugins
```
alias(libs.plugins.google.services)
```
#### 🍪 build.gradle (Module:app) - dependencies
```
implementation platform(libs.firebase.bom)
implementation libs.firebase.analytics
implementation libs.firebase.database
```
#### 🔌 build.gradle (Project) - plugins
```
alias(libs.plugins.google.services) apply false
```