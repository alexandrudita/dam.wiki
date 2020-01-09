### Informatii

Salvarea starii unei activitati este gestionata in mod automat de catre sistemul de operare Android prin intermediul obiectul savedInstanceState de tip Bundle, primit ca parametru de intrare de catre metoda onCreate. 
Scopul acestei salvari este de a pastra pe ecranul dispozitivului mobil informatiile introduse de utilizator atunci cand acesta executa anumite operatii precum: rotirea dispozitivului mobil, introducerea in backgroud a aplicatiei etc. 

Cu toate acestea, exista cateva situatii in care salvarea automata nu functioneaza in special pentru lucrul cu listele Java incarcate in memorie fara a le prelua dintr-o sursa permanenta de date(baza de date locala - Sqlite; baza de date la distanta - Firebase sau serviciu web; fisiere de preferinte. 

Prin urmare, daca listele Java sunt utilizate pentru popularea unor componente vizuale(ex ListView) ar trebui suprascrisa metoda onSaveInstanceState pentru a adauga in obiectul **savedInstanceState** listele Java. 

In urmatoarele link-uri sunt prezentate mecanismele pentru salvarea/restaurarea starii unei activitati:

* https://developer.android.com/guide/components/activities/activity-lifecycle
* https://medium.com/@doyouseeitmyway/save-and-restore-instance-state-made-easy-cf6f175f54b0