### Informatii aprofundate

* **Sqlite** -> platforma Android utilizeaza SQLite ca sistem de gestiune al bazelor de date. Aceasta
 este o baza de date SQL open source, care permite stocarea datelor intr-un fisier text pe 
 dispozitivul mobil. SQLite este direct integrata in sistemul de operare, prezentand toate caracteristicile 
 unei baze de date relationale, iar pentru utilizarea acesteia de catre aplicatiile mobile nu este 
 necesar folosirea unui conector, precum JDBC sau ODBC. Tipurile de date acceptate de Sqlite sunt: 
 TEXT, NUMERIC, REAL, INTEGER, BLOB.
* **Room** -> Este un framework care adauga un nivel de abstractizare peste Sqlite pentru a facilita
 accesul aplicatiei mobile catre aceasta baza de date. Framework pune la dispozitia utilizatorilor o 
 serie de adnotari ce se pot aplica la nivelul claselor, atributelor sau metodelor. Rolul acestor 
 adnotari este de a genera codul necesar pentru realizarea operatiilor de tip DDL si DML asupra bazei 
 de date. Din punctul de vedere al arhitecturii, Room este formata din trei componente principale, 
 si anume: 
  * _**database**_ --> este o clasa abstracta ce extinde RoomDatabase, fiind responsabila cu proiectarea 
  bazei de date si deschiderea conexiunilor dintre aplicatia mobila si SQLite. De asemenea, contine lista 
  tabelelor si o serie de metode abastracte care returneaza instante ale claselor adnotate cu @Dao;
  * _**entity**_ --> este reprezentata de acele clase Java adnotate cu @Entity, acestea fiind tabelele
   bazei de date; 
  * _**Dao**_ --> este reprezentata de acele interfete din Java adnotate cu @Dao. Scopul lor este de 
  a realiza operatiile de tip DML asupra entitatilor definite anterior;
Mai multe detalii despre Room puteti gasi [aici](https://developer.android.com/training/data-storage/room)
* **@Database** -> adnotare utilizata la nivelul clasei abstracte care reprezinta managerul de proiectare a bazei de date. 
Aceasta adnotare are trei proprietati, si anume: 
  * entities - contine lista de clase Java adnotate cu @Entity ce reprezinta tabelele bazei de date;
  * exportSchema - variabila boolean, care asigura crearea unui fisier la nivelul dispozitivului mobil
   ce contine schema bazei de date, daca valoarea acesteia este true; 
  * version - variabila int ce reprezinta versiunea bazei de date. 
* **@Dao** -> adnotare utilizata asupra unei interfete Java, nu contine proprietati.
* **@Entity** -> adnotare utilizata asupra claselor Java reprezentand structura tabelei din baza de date.
 Contine o proprietate de tip String ce reprezinta numele tabelei. 
* **@ColumnInfo** -> este aplicata asupra campurilor din clasa adnotata cu @Entity, reprezentand coloana unei tabele. 
* **@Insert** -> este aplicata asupra unei metode din cadrul interfetei adnotate cu @Dao, prin intermediul 
careia la runtime compilatorul extrage scriptul sql pentru operatia de insert. 
* **@Update** -> este aplicata asupra unei metode din cadrul interfetei adnotate cu @Dao, prin intermediul 
careia la runtime compilatorul extrage scriptul sql pentru operatia de update. 
* **@Delete** -> este aplicata asupra unei metode din cadrul interfetei adnotate cu @Dao, prin intermediul 
careia la runtime compilatorul extrage scriptul sql pentru operatia de delete. 
* **@Query** -> este aplicata asupra unei metode din cadrul interfetei adnotate cu @Dao. Are o singura proprietate, 
care este obligatorie, ce contine cod sql, reprezentand selectul pe care il apeleaza Room la executie
* **@TypeConverter** -> este aplicata asupra unor metode. Asigura conversia intre doua tipuri de date 
neomogene. Este utilizata in special pentru conversia de la Date la Long/int/String si invers. 
* **@TypeConverters** -> este aplicata asupra clasei abstracte care extinde RoomDatabase. Are o singura 
proprietate care prezinta lista de converters pe care Room ar trebui sa-i aplice in momentul executarii 
operatiilor de tip select, insert si update. 

### Room Gradle dependencies 
    implementation 'androidx.room:room-common:2.4.3'
    implementation 'androidx.room:room-runtime:2.4.3'
    annotationProcessor 'androidx.room:room-compiler:2.4.3'

### Schema integrare Room & SQLite intr-o aplicatie mobila

![Integrare Room & SQLite](https://github.com/alexandrudita/dam/blob/master/diverse/integrare_room.png)