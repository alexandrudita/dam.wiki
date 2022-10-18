Scopul acestui tutorial este de a realiza o aplicatie mobila care sa contina toate setarile necesare pentru implementarea unui meniu navigabil. Reprezinta suportul pentru seminarul 4 din cadrul laboratorului **Dispozitive si Aplicatii Mobile**

### 1. Creare proiect
Crearea proiectul se poate face prin File->New->New Project.

### 2. Adaugare activitate de tip meniu
In ecranul pentru selectia tipului activitatii principale sa se aleaga optiunea 'Navigation Drawer Activity'.

### 3. Detalii aplicatie mobila
Completati urmatoarele campuri: 
 * 'Application Name' - **DamNavigationDrawer**, reprezentand numele aplicatiei; 
 * 'Package name' - **eu.ase.ro.dam**, fiind numele pachetului principal in care se vor adauga toate clasele Java ale proiectului. 

La final apasati **Finish**.

### 4. Modificare MainActivity
Deschideti clasa java/eu/ase/ro/dam/MainActivity. Modificati continutul acesteia astfel: 

    public class MainActivity extends AppCompatActivity {
    
        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);
        }
    }

### 5. Stergere pachet ui [Optional]
Din java/eu/ase/ro/dam sa se elimine pachetul **ui**, daca exista.

### 6. Stergere navigation [Optional]
Din res sa se elimine folderul **navigation**, daca exista.

### 7. Stergere fisier main.xml
Din res/menu sa se elimine fisierul **main.xml**.

### 8. Stergere fisiere fragment_*.xml
Din res/layout sa se elimine fisierele: **fragment_gallery.xml**, **fragment_home.xml**, **fragment_share.xml**, **fragment_send.xml**, **fragment_slideshow.xml**, **fragment_tools.xml**(daca exista).

### 9. Continut activity_main.xml
Deschideti fisierul **activity_main.xml** din res/layout. Continutul acestuia ar trebui sa **NU** fie modificat.

### 10. Continut app_bar_main.xml
Deschideti fisierul **app_bar_main.xml** din res/layout. Continutul acestuia ar trebui sa **NU** fie modificat.

### 11. Modificare content_main.xml
Deschideti fisierul **content_main.xml** din res/layout. Continutul acestuia ar trebui sa fie: 

        <FrameLayout
          android:id="@+id/main_frame_container"
          android:layout_width="match_parent"
          android:layout_height="match_parent"
          app:layout_constraintEnd_toEndOf="parent"
          app:layout_constraintStart_toStartOf="parent"
          app:layout_constraintTop_toTopOf="parent" />

### 12. Continut nav_header_main.xml
Deschideti fisierul **nav_header_main.xml** din res/layout. Continutul acestuia ar trebui sa **NU** fie modificat.

### 13. Modificati activity_main_drawer.xml
Deschideti fisierul **activity_main_drawer.xml** din res/menu. Continutul acestuia ar trebui sa **NU** fie modificat.

### 14. Adaugare meniu in MainActivity
Deschideti clasa MainActivity din pachetul eu.ase.ro.dam. 
Modificati continutul astfel: 

    public class MainActivity extends AppCompatActivity {
    
        private DrawerLayout drawerLayout;
    
        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);
            configNavigation();
        }
    
        private void configNavigation() {
            Toolbar toolbar = findViewById(R.id.toolbar);
            setSupportActionBar(toolbar);
            drawerLayout = findViewById(R.id.drawer_layout);
            ActionBarDrawerToggle actionBarDrawerToggle = new ActionBarDrawerToggle(
                    this,
                    drawerLayout,
                    toolbar,
                    R.string.navigation_drawer_open,
                    R.string.navigation_drawer_close);
            drawerLayout.addDrawerListener(actionBarDrawerToggle);
            actionBarDrawerToggle.syncState();
        }
    }

### 15. Rulati aplicatia
Aplicatia o puteti instala fie pe un emulator, fie pe un dispozitiv mobil cu sistem de operare Android. 