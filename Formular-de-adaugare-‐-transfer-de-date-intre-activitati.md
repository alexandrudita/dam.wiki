### ❗ Introducere
Scopul acestui tutorial este de a prezenta pasii necesari pentru preluarea informatiilor de la utilizator prin intermediul unui formular de adaugare si transferul acestora catre o activitate principala. Reprezinta suportul pentru seminarul 3 din cadrul laboratorului **Dispozitive si Aplicatii Mobile**.

### 📖 Definitii
- **Formular de adaugare:** 
  - este o activitate normala care are un singur scop, si anume: preluare tuturor informatiilor de la utilizator necesare unei alte activitati din aplicatie.
  - ciclul de viata este scurt
  - este formata din componente vizuale necesare preluarii de informatii precum: TextInputEditText, Spinner, RadioButton, CheckBox, EditText etc.
  - este deschisa prin intermediul unui eveniment declansat in cadrul unei activitati

### 💥 Nota
- **MainActivity** - denumim activitatea la nivelul careia dorim sa incarcam informatiile preluate de la utilizator
- **SecondActivity** - denumim formularul de adaugare deschis din *MainActivity* si care contine toate componentele vizuale necesare pentru preluarea informatiilor dorite

### 1️⃣ Creare ActivityResultLauncher
Deschideti **MainActivity** pentru a defini un obiect de tipul *ActivityResultLauncher* astfel:
private ActivityResultLauncher<Intent> activityResultLauncher;

Pentru inregistrarea unui Launcher este necesar sa se defineasca urmatoarele elemente: **ActivityResultContracts.StartActivityForResult** si **ActivityResultCallback<ActivityResult>**

#### 👉 Creare ActivityResultContracts.StartActivityForResult
        ActivityResultContracts.StartActivityForResult contract = new ActivityResultContracts.StartActivityForResult();

#### 👉 Creare ActivityResultCallback<ActivityResult>

        ActivityResultCallback<ActivityResult> callback = new ActivityResultCallback<ActivityResult>() {
            @Override
            public void onActivityResult(ActivityResult result) {
                if (result.getResultCode() == RESULT_OK && result.getData() != null) {
                  //TODO procesati infromatiile din result.getData (Intent) care au fost trimise din SecondActivity
                }
            }
        };

#### 👉 Inregistrare Launcher
        activityResultLauncher = registerForActivityResult(contract, callback);

### 2️⃣ Pornire SecondActivity prin intermediul Launcherului
In **MainActivity** se identifica un eveniment la nivelul caruia se porneste **SecondActivity**. 

In cadrul acestui tutorial se foloseste onClickListener.

    @NonNull
    private View.OnClickListener getOnClickListener() {
        return new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent intent = new Intent(getApplicationContext(), SecondActivity.class);
                //pornire activitate secundara
                //TODO adaugare informatii extra daca este cazul 
                //intent.putExtra("KEY", value);
                addStudentLauncher.launch(intent);
            }
        };
    }

### 3️⃣ Preluare Intent in SecondActivity
Se deschide activitatea de tip formular **SecondActivity**. 
La nivelul acesteia trebuie preluat intent-ul trimis in metoda *launch* din **MainActivity** pentru:
- a citi informatiile pasate din activitatea principala (daca este cazul)
- pentru a trimite mai tarziu informatiile preluate de la utilizator



      private Intent intent;
  
      @Override
      protected void onCreate(Bundle savedInstanceState) {
          super.onCreate(savedInstanceState);
          setContentView(R.layout.activity_add);
          //TODO initializare componente
          intent = getIntent();
          //TODO preluare informatii din intent daca este cazul.
      }


### 4️⃣ Transmitere informatii catre MainActivity
Intr-un eveniment atasat unui buton din **SecondActivity** se vor adauga urmatoarele linii pentru a transmite obiectul creat pe baza informatiilor preluate de la utilizator.

    public static final String SERIALIZABLE_OBJECT_KEY = "SERIALIZABLE_OBJECT_KEY";

    @NonNull
    private View.OnClickListener getSaveClickListener() {
        return new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (isValid()) {
                    SerializableObject object = buildSerializableObject();
                    //Atasarea obiectului create pe intent-ul primit din MainActivity
                    intent.putExtra(SERIALIZABLE_OBJECT_KEY, object);
                    //trimiterea intentul catre MainActivity impreuna cu un resultCode
                    setResult(RESULT_OK, intent);
                    //distrugerea formularului si revenirea catre MainActivity
                    finish();
                }
            }
        };
    }


![Formular Adaugare Date](https://github.com/alexandrudita/dam/blob/master/diverse/formular_adaugare.jpg)