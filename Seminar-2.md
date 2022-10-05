### Layout studiat
Layouturile definesc structura interfetei grafice in aplicatiile mobile. Rolul acestora este de a gazdui diferite componente vizuale (widgets) intr-o anumita ordine.

* **ConstraintsLayout** -> reprezinta o combinatie intre LinearLayout si RelativeLayout. Proprietati specifice: layout_constraintStart_toStartOf, layout_constraintStart_toBottomOf, layout_constraintStart_toEndOf, layout_constraintStart_toTopOf, layout_constraintTop_toTopOf ..., layout_constraintBottom_toBottomOf etc

   Mai multe detalii [aici](https://developer.android.com/reference/android/support/constraint/ConstraintLayout)

![Constraint Layout](https://github.com/alexandrudita/dam/blob/master/diverse/constraint_layout.png)

### Componente vizuale:
* **RadioGroup** -> container special utilizat pentru gazduirea mai multor RadioButton-uri. Are aceleasi proprietati ca LinearLayout. Acesta asigura crearea unui context special pentru RadioButton-urile din interiorul sau, asigurand alegerea unei singure optiuni dintr-un set. 

   Mai multe detalii [aici](https://developer.android.com/reference/android/widget/RadioGroup)
* **RadioButton** -> O componenta vizuala ce are proprietatea checked pentru a stoca raspunsul utilizatorului. 

   Mai multe detalii [aici](https://developer.android.com/guide/topics/ui/controls/radiobutton)
* **TextInputLayout** -> este o componenta vizuala care este formata dintr-un EditText, iar in momentul in care user-ul completeaza campul hint-ul EditTextului este transformat intr-un TextView. 

   Mai multe detalii [aici](https://developer.android.com/reference/android/support/design/widget/TextInputLayout)
* **Spinner** -> este o componenta vizuala ce asigura selectia unei optiuni dintr-o lista derulanta. Lista se incarca intr-un Spinner prin intermediul unui Adapter. 

   Mai multe detalii [aici](https://developer.android.com/guide/topics/ui/controls/spinner)
* **FloatingActionButton** -> este o componenta vizuala ce a aparut in versiunile recente ale Android-ului, reprezentand o varianta imbunatatita a Button-ului. Acesta are forma de cerc, si inlocuieste eticheta cu o imagine vectoriala, ce se poate adauga in res/drawable. 

   Mai multe detalii [aici](https://developer.android.com/reference/android/support/design/widget/FloatingActionButton)

### Alte elemente:
* **findViewById()** -> metoda ce apartine de AppCompatActivity. Este responsabila cu instantierea unui obiect Java de tipul componentelor vizuale cu corespondentul din layout(fisiere xml). Are un singur parametru de intrare de tip int, care reprezinta id-ul widget-ului(valoarea proprietatii android:id din xml)
* **getApplicationContext** -> metoda ce apartine clasei AppCompatActivity, fiind utilizata pentru obtinerea contextului aplicatiei mobile. Contextul reprezinta mediul de care se leaga toate componentele vizuale si activitatile. Fiecare solutie mobila are un context definit, astfel incat sistemul de operare Android sa stie ce informatii incarca in ecranul utilizatorului intr-un anumit moment de timp. 
* **setOnClickListener** -> metoda ce apartine unor componente, precum: Button sau FloatingActionButton. Este declansata in momentul in care utilizatorul apasa pe componenta vizuala. Primeste ca parametru de intrare o instanta a unei clasei ce trebuie sa implementeze interfata View.OnclickListener. In momentul in care se implementeaza aceasta interfata este obligatoriu suprscrierea metodei onClick. In interiorul acesteia se adauga codul care e doreste sa se execute in momentul declansarii acestui eveniment.
* **Intent** -> este o clasa care permite deschiderea unei activitati din interiorul alteia. De asemenea, este utilizata pentru transmiterea diferitelor tipuri de date intre activitati. Permite transferul atat a tipurilor primitive - int, long, double, String, cat si a clasele custom - acestea trebuie sa implementeze Serializable sau Parcelable. Constructorul clasei primeste Contextul aplicatiei si class type-ul activitatii pe care o deschidem. 
* **startActivity** -> metoda ce apartine clasei AppCompatActivity, scopul metodei fiind deschidere unei activitati din interiorul alteia. Constructorul acesteia
* **Adapter** -> O clasa utilitara care se comporta ca o punte intre componentele vizuale si o lista de elemene. Creaza view-urile pentru fiecare element al unei liste de obiecte. De asemenea, ofera accesul din interfata la lista de obiecte. 
* **ArrayAdapter** -> este un adapter care foloseste un vector de obiecte. Sursa de preluare a vectorului poate sa fie: in memoria Java, din baza de date, din retea sau din strings.xml. Acest adapter este responsabil sa incarce fiecare element al vectorului intr-un TextView. De asemenea, Textview-ul este populat cu metoda toString() al obiectelor din vector.
* **string-array** -> tag utilizat pentru definirea unui vector static in res/values/strings.xml

#### Alte tipuri de layouturi recomandate pentru studiu individual

* **LinearLayout** -> pozitioneaza toate componentele vizuale intr-o singura directie (verticala/orizontala). Directia este specificata cu ajutorul proprietatii 'android:orientation'. De asemenea, permite distribuirea dinamica a spatiului intre componentele vizuale, prin intermediul proprietatilor: 
  * weightSum - este populata la nivelul tag-ului <LinearLayout>; valoarea acesteia este un intreg (nu conteaza valoarea) ce reprezinta numarul de unitati pe care containerul le poate imparti; 
  * layout_weight - este populat la nivelul componentelor vizuale. Valoarea acesteia este in intervalul [0, weightSum]. Aceasta reprezentand proportia spatiului ocupat de componenta vizuala in container; Pentru folosirea acestor proprietati este necesar ca layout_width sau layout_height sa aiba valoarea 0dp (aceasta decizie este luata in functie de valoarea proprietatii android:orientation, daca este vertical atunci layout_height este marcat cu 0, altfel layout_width).

   Mai multe detalii [aici](https://developer.android.com/reference/android/widget/LinearLayout)
 
![Linear Layout Vertical](https://github.com/alexandrudita/dam/blob/master/diverse/linear_layout_vertical.png)
![Linear Layout Horizontal](https://github.com/alexandrudita/dam/blob/master/diverse/linear_layout_horizontal.png)

* **RelativeLayout** -> afiseaza elementele vizuale in pozitii relative. Pozitia se poate stabili atat in functie de parinte cat si de celelalte componente vizuale. Pozitia este stabilita din punctul stange-sus. Proprietati specifice: layout_alignParentTop, layout_alignParentLeft, layout_alignParentRight, layout_alignParentBottom, layout_centerVertical, layout_centerHorizontal, layout_below, layout_above, layout_toRightOf, layout_toLeftOf 

   Mai multe detalii [aici](https://developer.android.com/reference/android/widget/RelativeLayout)

![Relative Layout](https://github.com/alexandrudita/dam/blob/master/diverse/relative_layout.png)

* **DrawerLayout** -> utilizat pentru desenul meniurilor navigabile.  

   Mai multe detalii [aici](https://developer.android.com/reference/android/support/v4/widget/DrawerLayout)

* **FrameLayout** -> afiseaza o singura componenta in ecran. Este utilizat in special pentru afisarea fragmentelor.

   Mai multe detalii [aici](https://developer.android.com/reference/android/widget/FrameLayout)

* **CoordinatorLayout** -> deriva din FrameLayout, fiind utilizat pentru afisarea Chrome-ului sau componentei NavigationDrawer.

   Mai multe detalii [aici](https://developer.android.com/reference/android/support/design/widget/CoordinatorLayout)

