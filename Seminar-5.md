### 📚 Informatii aprofundate

* **Bundle** -> clasa container responsabila cu stocarea difertelor informatii ce se doresc 
a se transmite intre activitati sau de la o activitate catre un fragment. 
Din punct de vedere tehnic are aceeasi structura ca un Map. 
Aceasta clasa dispune de metode de tipul cheie-valoare a caror denumire incepe cu 'put'.
 Metoda **onCreate()** prezinta un parametru de intrare de tip Bundle, 
 denumit onSavedInstanceState fiind utilizat in salvarea starii unei activitati. 
* **setArguments()** -> metoda disponibila la nivelul clasei **Fragment**. Asigura transferul de informatii 
de la o activitate catre fragment. Prezinta un singur parametru de intrare de tip Bundle.
* **notifyDataSetChanged()** -> metoda disponibila la nivelul clasei ArrayAdapter. 
Este responsabila cu reconstruirea adapter-ului asociat unei componente vizuale de tip listare. 
Este utilizata in momentul in care lista Java folosita in construirea adapterului isi modifica 
continutul (adaugare/stergere/modificare obiecte)
* **menu** -> folderul care contine xml-urile coresponzatoare unui meniu
* **Parcelable** -> clasa specializata din Android care permite serializarea obiectelor custom transferate intre activitati sau de la o activtate catre un fragment, cu ajutorul unui Bundle. Mai multe detalii in documentatia oficiala: [aici](https://developer.android.com/reference/kotlin/android/os/Parcelable)

### 📑 Meniu clasic:
Mai multe informatii despre adaugare unui meniu clasic puteti gasi [aici](https://github.com/alexandrudita/dam/wiki/Tutorial-%E2%80%90-Adaugarea-unui-meniu-clasic-intr%E2%80%90o-activitate).
 