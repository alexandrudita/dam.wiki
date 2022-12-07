### Informatii aprofundate:

* **onDraw**-> metoda ce apartine clasei View. Asigura desenarea componentelor vizuale pe ecranul 
dispozitivului mobil. Este metoda suprascrisa in momentul in care se doreste definirea unei 
componente vizuale custom.  
* **canvas** -> obiect utilizat pentru desenarea graficelor. Este initializat prin clasa View, fiind 
parametru de intrare al metodei onDraw
* **getHeight** -> metoda disponibila la nivelul clasei Canvas. Ofera informatii despre inaltimea 
dispozitivului mobil
* **getWidth** -> metoda disponibila la nivelul clasei Canvas. Ofera informatii despre latimea 
dispozitivului mobil

* **AlertDialog** -> clasa pusa la dispozitie de pachetul Android, fiind utilizata pentru afisare mesajelor de tip pop-up pe ecranul dispozitivului mobil. Pentru a defini o instanta de tip **AlertDialog** este necesar utilizarea clasei **Builder** care primeste ca parametru de intrare contextul aplicatiei. Mai multe detalii gasiti [aici](https://developer.android.com/reference/android/app/AlertDialog)
* **setTitle** -> metoda pusa la dispozitie de catre **AlertDialog.Builder**, pentru a adauga numele ce apare pe bara de actiune a popup-ului. Are doua forme de implementare, si anume: accepta string ca parametru de intare, respectiv id-ul unei resurse din strings.xml
* **setMessage** -> metoda pusa la dispozitie de catre **AlertDialog.Builder**, pentru a adauga mesajul ce apare pe popup. Are doua forme de implementare, si anume: accepta string ca parametru de intare, respectiv id-ul unei resurse din strings.xml
* **setPositiveButton** -> metoda pusa la dispozitie de catre **AlertDialog.Builder**, pentru a adauga un buton, care reprezinta actiunea ce trebuie executata daca utilizatorul **este de acord** cu mesajul afisat. Metoda asteapta ca parametru de intrare eticheta butonului, precum si o implementare a evenimentului de click asociat. 
* **setNegativeButton** -> metoda pusa la dispozitie de catre **AlertDialog.Builder**, pentru a adauga un buton, care reprezinta actiunea ce trebuie executata daca utilizatorul **nu este de acord** cu mesajul afisat. Metoda asteapta ca parametru de intrare eticheta butonului, precum si o implementare a evenimentului de click asociat.
* **create** -> metoda ce apartine de **AlertDialog.Builder**, iar rolul acesteia este de a initializa in memorie o variabile de tip **AlertDialog**.
* **show** -> metoda ce aprtine de **AlertDialog** asigurand afisarea popup-ului pe ecranul dispozitivului mobil.

### Grafic de tip bar 
![Grafic de tip bar](https://github.com/alexandrudita/dam/blob/master/diverse/grafic_tip_bar.png)