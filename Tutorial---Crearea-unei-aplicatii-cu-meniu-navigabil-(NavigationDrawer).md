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
Deschideti fisierul **activity_main.xml** din res/layout. Continutul acestuia ar trebui sa fie: 

    <?xml version="1.0" encoding="utf-8"?>
    <androidx.drawerlayout.widget.DrawerLayout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        xmlns:tools="http://schemas.android.com/tools"
        android:id="@+id/drawer_layout"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:fitsSystemWindows="true"
        tools:openDrawer="start">
        
        <include
            layout="@layout/app_bar_main"
            android:layout_width="match_parent"
            android:layout_height="match_parent" />
        
        <com.google.android.material.navigation.NavigationView
            android:id="@+id/nav_view"
            android:layout_width="wrap_content"
            android:layout_height="match_parent"
            android:layout_gravity="start"
            android:fitsSystemWindows="true"
            app:headerLayout="@layout/nav_header_main"
            app:menu="@menu/activity_main_drawer" />
    </androidx.drawerlayout.widget.DrawerLayout>

### 10. Continut app_bar_main.xml
Deschideti fisierul **app_bar_main.xml** din res/layout. Continutul acestuia ar trebui sa fie: 

    <?xml version="1.0" encoding="utf-8"?>
    <androidx.coordinatorlayout.widget.CoordinatorLayout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        xmlns:tools="http://schemas.android.com/tools"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        tools:context=".MainActivity">
    
        <com.google.android.material.appbar.AppBarLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:theme="@style/AppTheme.AppBarOverlay">
    
            <androidx.appcompat.widget.Toolbar
                android:id="@+id/toolbar"
                android:layout_width="match_parent"
                android:layout_height="?attr/actionBarSize"
                android:background="?attr/colorPrimary"
                app:popupTheme="@style/AppTheme.PopupOverlay" />
    
        </com.google.android.material.appbar.AppBarLayout>
    
        <com.google.android.material.floatingactionbutton.FloatingActionButton
            android:id="@+id/fab"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="bottom|end"
            android:layout_margin="@dimen/fab_margin"
            app:srcCompat="@android:drawable/ic_dialog_email" />
    
        <include layout="@layout/content_main" />
    
    </androidx.coordinatorlayout.widget.CoordinatorLayout>

### 11. Modificare content_main.xml
Deschideti fisierul **content_main.xml** din res/layout. Continutul acestuia ar trebui sa fie: 

    <?xml version="1.0" encoding="utf-8"?>
    <androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        xmlns:tools="http://schemas.android.com/tools"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:layout_behavior="@string/appbar_scrolling_view_behavior"
        tools:showIn="@layout/app_bar_main">
    
        <FrameLayout
            android:id="@+id/main_frame_container"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent" />
            
    </androidx.constraintlayout.widget.ConstraintLayout>

### 12. Continut nav_header_main.xml
Deschideti fisierul **nav_header_main.xml** din res/layout. Continutul acestuia ar trebui sa fie: 

    <?xml version="1.0" encoding="utf-8"?>
    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        android:layout_width="match_parent"
        android:layout_height="@dimen/nav_header_height"
        android:background="@drawable/side_nav_bar"
        android:gravity="bottom"
        android:orientation="vertical"
        android:paddingLeft="@dimen/activity_horizontal_margin"
        android:paddingTop="@dimen/activity_vertical_margin"
        android:paddingRight="@dimen/activity_horizontal_margin"
        android:paddingBottom="@dimen/activity_vertical_margin"
        android:theme="@style/ThemeOverlay.AppCompat.Dark">
    
        <ImageView
            android:id="@+id/imageView"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:contentDescription="@string/nav_header_desc"
            android:paddingTop="@dimen/nav_header_vertical_spacing"
            app:srcCompat="@mipmap/ic_launcher_round" />
    
        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:paddingTop="@dimen/nav_header_vertical_spacing"
            android:text="@string/nav_header_title"
            android:textAppearance="@style/TextAppearance.AppCompat.Body1" />
    
        <TextView
            android:id="@+id/textView"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/nav_header_subtitle" />
    
    </LinearLayout>

### 13. Modificati activity_main_drawer.xml
Deschideti fisierul **activity_main_drawer.xml** din res/menu. Continutul acestuia ar trebui sa fie: 

    <?xml version="1.0" encoding="utf-8"?>
    <menu xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:tools="http://schemas.android.com/tools"
        tools:showIn="navigation_view">
    
        <group android:checkableBehavior="single">
            <!-- adaugati <item> pentru fiecare optiune pe care o doriti in meniul lateral-->
            <item
                android:id="@+id/main_nav_home"
                android:icon="@android:drawable/ic_menu_camera"
                android:title="@string/main_nav_home_title" />
        </group>
    </menu>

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