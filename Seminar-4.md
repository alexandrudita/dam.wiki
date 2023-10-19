### Informatii aprofundate
* **notifyDataSetChanged()** -> metoda disponibila la nivelul clasei ArrayAdapter. 
Este responsabila cu reconstruirea adapter-ului asociat unei componente vizuale de tip listare. 
Este utilizata in momentul in care lista Java folosita in construirea adapterului isi modifica 
continutul (adaugare/stergere/modificare obiecte)
* **getView()** -> metoda disponibila la nivelul clasei BaseAdapter (extinsa de ArrayAdapter) care 
este responsabila cu transformarea unui obiect Java intr-un control vizual configurat prin intermediul 
fisierelor xml din layout (fie custom definit in **res/layout** din proiect, fie predefinit in 
**res/layout** din framekwork-ul Android)
### Extra info
* **setOnItemClickListener** -> metoda disponibila la nivelul clasei ListView, fiind utilizata 
pentru atasarea evenimentul de click pe un element din lista vizuala. Ofera ca parametru de intrare 
pozitia pe care s-a apasat. 
* **setSelection** -> metoda disponibila la nivelul clasei Spinner, fiind utilizata pentru afisarea
 pe ecranul dispozitivului mobil a elementului de pe pozitia 'i' din lista de optiuni. 
* **check** -> metoda disponibila la nivelul clasei RadioGroup, fiind utilizata pentru selectarea
 RadioButton-ului cu id-ul specificat ca parametru de intrare.
* **hasExtra** -> metoda disponibila la nivelul clasei Intent, fiind utilizata pentru a se verifica
 daca intentul contine un parametru cu numele specificat. 

### Alte informatii
* **getSelectedItem()** -> metoda disponibila la nivelul obiectelor de tip Spinner. Returneaza valoarea selectata de utilizator din lista de optiuni. 
* **getCheckedRadioButtonId()** -> metoda disponibila la nivelul obiectelor de tip RadioGroup. Returneaza id-ul RadioButton-ului din interiorul grupului care are proprietatea **checked = true**. 

### Adapter Personalizat - Design: 

![adapter personalizat](https://github.com/alexandrudita/dam/blob/master/diverse/adapter_personalizat_student.PNG)
