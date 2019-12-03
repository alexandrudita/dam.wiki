### Informatii aprofundate

* **AlertDialog** -> clasa pusa la dispozitie de pachetul Android, fiind utilizata pentru afisare mesajelor de tip pop-up pe ecranul dispozitivului mobil. Pentru a defini o instanta de tip **AlertDialog** este necesar utilizarea clasei **Builder**, care primeste ca parametru de intrare contextul aplicatiei. Mai multe detalii gasiti [aici](https://developer.android.com/reference/android/app/AlertDialog)

* **setTitle** -> metoda pusa la dispozitie de catre **AlertDialog.Builder**, pentru a adauga numele ce apare pe bara de actiune a popup-ului. Are doua forme de implementare, si anume: accepta string ca parametru de intare, respectiv id-ul unei resurse din strings.xml

* **setMessage** -> metoda pusa la dispozitie de catre **AlertDialog.Builder**, pentru a adauga mesajul ce apare pe popup. Are doua forme de implementare, si anume: accepta string ca parametru de intare, respectiv id-ul unei resurse din strings.xml

* **setPositiveButton** -> metoda pusa la dispozitie de catre **AlertDialog.Builder**, pentru a adauga un buton, care reprezinta actiunea ce trebuie executata daca utilizatorul **este de acord** cu mesajul afisat. Metoda asteapta ca parametru de intrare eticheta butonului, precum si o implementare a evenimentului de click asociat. 

* **setNegativeButton** -> metoda pusa la dispozitie de catre **AlertDialog.Builder**, pentru a adauga un buton, care reprezinta actiunea ce trebuie executata daca utilizatorul **nu este de acord** cu mesajul afisat. Metoda asteapta ca parametru de intrare eticheta butonului, precum si o implementare a evenimentului de click asociat.
 
* **create** -> metoda ce apartine de **AlertDialog.Builder**, iar rolul acesteia este de a initializa in memorie o variabile de tip **AlertDialog**.
  
* **show** -> metoda ce aprtine de **AlertDialog** asigurand afisarea popup-ului pe ecranul dispozitivului mobil.

* **Paramentru in Strings.xml** -> In strings.xml se pot adauga mesaje statice cu parametru. Regula de forma a acestora este: **%<nr_parametru>$<tip_date>**, unde nr_parametru - este o valoare > 0, reprezentand pozitia parametrului din metoda **getString** pe care Android il utilizeaza; tip_date - se poate afisa s(string), i(int), d(double). Exemplu: _<string name="name_key">Buna %1$s</string>_  

* **getString** -> metoda pusa la dispozitie de pachetul core Android. Este utilizata pentru incarcarea unui text din strings.xml. Are doua implementari, prima accepta doar id-ul resursei din strings.xml, iar cea de a doua accepta, pe langa id-ul resurse si un numarul variabil de paramentri care reprezinta valorile variabilelor dinamice declarate in strings.xml. Mai multe detalii gasiti [aici](https://developer.android.com/guide/topics/resources/string-resource#formatting-strings)