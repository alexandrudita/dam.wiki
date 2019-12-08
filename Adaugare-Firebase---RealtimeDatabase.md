Scopul acestui tutorial este de a prezenta pasii necesari pentru adaugarea in cadrul unui proiect Android a unei conexiuni la o baza de date de tip Firebase. Se va integra baza de date RealtimeDatabase care are ca scop stocarea informatiilor si notificarea in timp real a tuturor dispozitivelor mobile care au aplicatia mobila instalata in momentul in care asupra sursei de date este interceptata o modificare(insert/update/delete). 

## 1. Autentificare pe Firebase

Se acceseaza adresa [https://firebase.google.com/](https://firebase.google.com/) cu ajutorul unui cont Google. 

## 2. Crearea unei baze de date Firebase

Platforma Google pentru Firebase pune la dispozitia utilizatorilor un Cloud pentru stocarea bazelor de date. 
In cadrul acestui pas se va realiza configurarea unei baze de date in acest Cloud. 

### 2.1 Accesare sectiune _Your Firebase project_

Dupa logare, in ecranul principal, se apasa pe butonul **Get Started**, moment in care sunteti directionat catre sectiunea **Your Firebase project**. 

### 2.2 Adaugare proiect

Se apasa pe butonul **Add project**. 
In ecranul redirectionat, introduceti numele bazei de date in campul **Enter your project name** si apasati **Continue**.
In urmatorul pas apasati pe **Continue** fara sa schimbati vreo configurare prestabilita. 
In sectiunea **Configure Google Analytics** selectati _Default Account for Firebase__ pentur popularea campului **_Choose or create a Google Analytics account_**. In final, apasati pe **Create project** si asteptati cateva secunde pana cand Firebase finalizeaza instalarea bazei de date in Clooud.

### 2.3 Adaugare Realtime Database in Cloud

Accesati link-ul [console.firebase.google.com](https://console.firebase.google.com/u/0/) care va redirectioneaza catre sectiunea **Your Firebase projects**. Aici ar trebui sa vedeti proiectul pe care l-ati configurat. Apasati pe butonul cu numele acestuia. 

In meniul lateral, accesat optiunea **Database** din Sectiunea **Develop**. In partea dreapta se va incarca un ecran pe care scrie **Cloud Firestore** si un un buton **Create database**. Apasati pe buton **Create database**. 

In popup-ul deschis, lasati optiunea _Start in production mode_bifata si apasati **Next**. In pasul urmator, alegeti locatia pentru stocarea informatiilor, ar trebui sa puneti una din valorile care incep cu **eur**. In final, apasati pe **Done**.

## 3 Adaugare Firebase in aplicatia mobila

Apasati pe optiunea **Project Overview** din meniul lateral. In ecranul redirectionat puteti vedea textul **Get started by adding Firebase to your app**, iar sub acesta se pot vizualiza trei butoane care au iconitele specifice platformelor pe care Firebase le poate integra, si anume: Ios, Android si web. Apasati pe iconita specifica Android, cel de al doilea buton. 

### 3.1 Generare fisier de configuratie. 

In ecranul curent completati campurile dupa cum urmeaza: 

* **Android package name** -> pentru numele pachetului este necesar sa intrare in fisierul build.gradle(Module:app) din poriectul Android pe care il deschideti in Android Studio. Aici cautati **applicationId**, valoarea acestei proprietati trebuie sa o completati in aceasta sectiune

* **App nickname** -> este un camp optional, puteti sa-l lasati necompletat. Deobicei se completeaza cand numele aplicatiei mobile este complex si se doreste o cautare mai rapid in consola Firebase. 

* **Debug signing certificate SHA-1** -> este un camp optional. Este folosit doar pentru adaugarea unor keyword-uri in firebase. In general este utilizat de catre aplicatiile aflate in productie pentru realizarea debug-ului. Nu trebuie completat in cazul unui proiect aflat in testare. 

Apasati pe butonul **Register app**

### 3.2 Adaugarea fisierului de configurare in aplicatia mobila

In acest pas, este prezentat modul si locatia in care trebuie adaugat fisierul **google-services.json** in cadrul proiectul Android Studio. 

Descarcati fisierul si adaugati-l in folderul **app**. Ca sa puteti vizualiza proiectul trebuie sa aveti perspectiva _Project_ selectata in Android Studio. La final, apasati **Next**.

### 3.3 Adaugare dependentelor Firebase in aplicatia mobila

Pentru realizarea acestui pas deschideti cele doua fisiere build.gradle din cadrul proiectului Android. 
Inainte de a face acest lucru, aveti grija sa bifati vizualizarea proiectului in modul **Android**.

Deschideti **build.gradle(Project:<project-name>)** si verificati urmatoarele linii: 
* sectiunea **repositories** sa contina _google()_ 
* sectiunea **dependencies** sa contina:

`
    dependencies {
        classpath 'com.android.tools.build:gradle:3.5.0'
        classpath 'com.google.gms:google-services:4.3.2'
    }
`

Deschideti **build.gradle(Module:App)** si adaugati urmatoarele linii: 
* valoarea proprietatii **minSdkVersion** sa fie 16

* in **dependencies**: 

`implementation 'com.google.firebase:firebase-analytics:17.2.0'`

 `implementation 'com.google.firebase:firebase-database:19.2.0'`

* la finalul fisierului: `apply plugin: 'com.google.gms.google-services'`

La final, apasati pe butonul **Sync now**. 

De asemenea, in sectiunea **Add Firebase SDK** din pasii de configurare, este prezentat continul celor doua fisiere build.gradle.  

Dupa ce proiectul s-a sincronizat cu succes, apasati pe butonul **Next** din pagina de configurare. 

### 3.4 Verificare conexiune intre Firebase si aplicatia mobila

In ultima sectiune din pasii de configurare puteti verifica integrarea din aplicatia mobila si Firebase. Pentru a face acest lucuru, dezinstalati aplicatia mobila de pe emulator/telefon si apasati butonul de Run din Android Studio. 
Daca procesul de configurare a fost in regula, ar trebui ca in browser sa va apara mesajul **Congratulations, you've successfully added Firebase to your app!**. 

