### Tipuri Layout
Layouturile definesc structura interfetei grafice in aplicatiile mobile. Rolul acestora este de a gazdui diferite componente vizuale(widgets) intr-o anumita ordine.
 
1. LinearLayout -> alineaza toate componentele vizuale intr-o singura directie(verticala/orizontala). Directia este specificata cu ajutorul proprietatii 'android:orientation'. De asemenea, permite distribuirea dinamica a spatiului intre componentele vizuale, prin intermediul proprietatilor: weightSum - este populata la nivelul tag-ului <LinearLayout>; valoarea acesteia este un intreg(nu conteaza valoarea) ce reprezinta numarul de unitati pe care containerul le poate imparti; layout_weight - este populat la nivelul componentelor vizuale. Valoarea acesteia este in intervalul [0, weightSum]. Aceasta reprezentand proportia spatiului ocupat de componenta vizuala in container; Pentru folosirea acestor proprietati este necesar ca layout_width sau layout_height sa aiba valoarea 0dp(aceasta decizie este luata in functie de valoarea proprietatii android:orientation, daca este vertical atunci layout_height este marcat cu 0, altfel layout_width).
Mai multe detalii [aici](https://developer.android.com/reference/android/widget/LinearLayout)
 
2. RelativeLayout -> afiseaza elementele vizuale in pozitii relative. Pozitia se poate stabili atat in functie de parinte cat si de celelalte componente vizuale. Pozitia este stabilita din punctul stange-sus. Proprietati specifice: layout_alignParentTop, layout_alignParentLeft, layout_alignParentRight, layout_alignParentBottom, layout_centerVertical, layout_centerHorizontal, layout_below, layout_above, layout_toRightOf, layout_toLeftOf 
Mai multe detalii [aici](https://developer.android.com/reference/android/widget/RelativeLayout)

3. ConstraintsLayout -> reprezinta o combinatie intre LinearLayout si RelativeLayout. Proprietati specifice: layout_constraintStart_toStartOf, layout_constraintStart_toBottomOf, layout_constraintStart_toEndOf, layout_constraintStart_toTopOf, layout_constraintTop_toTopOf ..., layout_constraintBottom_toBottomOf etc
Mai multe detalii [aici](https://developer.android.com/reference/android/support/constraint/ConstraintLayout)

4. DrawerLayout -> utilizat pentru desenul meniurilor navigabile.  
Mai multe detalii [aici](https://developer.android.com/reference/android/support/v4/widget/DrawerLayout)

5. FrameLayout -> afiseaza o singura componenta in ecran. Este utilizat in special pentru afiseaza fragmentelor.
Mai multe detalii [aici](https://developer.android.com/reference/android/widget/FrameLayout)

6. CoordinatorLayout -> deriva din FrameLayout, fiind utilizat pentru afisarea Chrome-ului sau componentei NavigationDrawer.
Mai multe detalii [aici](https://developer.android.com/reference/android/support/design/widget/CoordinatorLayout)

### Alte elemente
* **findViewById()** -> metoda ce apartine de AppCompatActivity. Este responsabila cu instantierea unui obiect Java de tipul componentelor vizuale cu corespondentul din layout(fisiere xml). Are un singur parametru de intrare de tip int, care reprezinta id-ul widget-ului(valoarea proprietatii android:id din xml)
* **Toolbar** -> clasa Java corespunzatoarea componentei vizuale <Toolbar>. Reprezinta bara de actiune dintr-o aplicatie mobila.
* **setSupportActionBar()** -> metoda ce apartine de AppCompatActivity. Este utilizata pentru a atasa unei activitati un obiect de tipul Toolbar. La nivel vizual, apare bara de actiune. Are un singur parametru de intrare de tip Toolbar
* **DrawerLayout** -> clasa Java corespunzatoare containerului DrawerLayout. Este utilizata pentru construirea meniul navigabil si manipularea evenimentelor acestuia. 
* **ActionBarDrawerToggle** -> clasa Java avand urmatoarele responsabilitati: asigura asocierea dintre Toolbar(bara de actiune) si DrawerLayout(meniul lateral); afiseaza la nivel de interfata burger menu in partea stanga-sus, iar prin apasarea acestuia este realizata actiunea de deschidere/inchidere a meniului lateral. Constructorul clasei primeste o instanta de tip Activity, un DrawerLayout, un Toolbar si doua id-uri din strings.xml care ar trebui sa aibe urmatoarele denumir: navigation_drawer_open, navigation_drawer_close(acestea reprezinta cele doua stari in care se poate afla ActionBarDrawerToggle). Daca cele doua id-uri nu sunt prezenta in strings.xml ar trebui adaugate. 
* **syncState()** -> metoda de la nivelul ActionBarDrawerToggle. Asigura sincronizarea starii instantei apelate.
* **<NavigationView>** -> componenta vizuala utilizata pentru implementarea meniului lateral. Container de care apartine este DrawerLayout. Este formata din doua elemente: _**header**_ - reprezinta partea superioara din meniu. Proprietate utilizata  'app:headerLayout' - valoarea acesteia fiind un fiser xml din res/layout; _**menu**_ - reprezinta optiunile meniului lateral. Proprietate utilizata 'app:menu' - valoarea acesteia fiind un fisier xml din res/menu. 