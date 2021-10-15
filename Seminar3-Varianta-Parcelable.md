Pentru a transmite obiecte custom prin Intent intre doua activitati este obligatoriu ca acea clasa 
sa implementeze una din urmatoarele interfete: *Serializable* sau *Parcelable*.  

In cadrul seminarului 3 a fost prezentata implementarea bazata de ***Serializable***, prin urmare in 
aceasta sectiuni puteti gasi modificarile necesare pentru a utiliza implementarea de tip 
***Parcelable***.

### Informatii generale
* **Parcel** -> Container de mesaje. Este folosit pentru a transmite obiecte java intre activitati.
* **Parcelable** -> Interfata implementata de clasele java pe care dorim sa le transmitem intre activitati prin intermediul unui Parcel. Permite scrierea si citirea dintr-un Parcel. Trebuie sa implementam doua metode: **writeToParcel()**, **describeContents()**. Trebuie definit un obiect public static numit CREATOR de tipul Parcelable.Creator pentru a se realiza operatie de citire. Obiectul Creator implementeaza metoda **createFromParcel()** care realizeaza citirea. Implementarea are o singura regula, si anume ordinea de citire trebuie sa fie identica cu cea de scriere.
* **putExtra()** -> metoda disponibila la nivelul clasei Intent, fiind utilizata pentru salvarea unui obiect custom in Intent. Clasa obiectului salvat implementeaza interfata Parcelable/Serializable.
* **getParcelableExtra()** -> metoda disponibila la nivelul clasei Intent, fiind utilizata pentru preluare unui obiect custom din Intent. Clasa obiectului preluat implementeaza interfata Parcelable. Parametrul de intrare reprezinta cheia pe care s-a salvat obiectiul prin apelul metodei **putExtra()**.

#### Arhiva proiectului este disponobila [aici](https://github.com/alexandrudita/dam/blob/master/diverse/Seminar3Parcelable.rar)
### Implemenarea clasei Student

    public class Student implements Parcelable {
    
        private String name;
        private int age;
        private Date enrollmentDate;
        private StudyType studyType;
        private String faculty;
    
        public Student(String name, int age, Date enrollmentDate, StudyType studyType, String faculty) {
            this.name = name;
            this.age = age;
            this.enrollmentDate = enrollmentDate;
            this.studyType = studyType;
            this.faculty = faculty;
        }
    
       //Getters & Setters implementation

        //Constructor apelat implicit de CREATOR pentru a realizarea conversia inversa de la fisier la obiect Student
        private Student(Parcel source) {
            //ordinea de scriere in fisier trebuie respectata si la citire
            name = source.readString();
            age = source.readInt();
            enrollmentDate = DateConverter.fromString(source.readString());
            studyType = FULL_TIME.name().equals(source.readString()) ? FULL_TIME : StudyType.DISTANCE;
            faculty = source.readString();
        }
    
        //Creatorul este public deoarece acesta trebuie sa fie invocat de pachetul
        // android care se afla in exteriorul clasei noastre
        //Este static deoarece dorim sa obtinem o instanta Java pe baza fisierului parcel,
        // ceea ce inseamna ca nu poate depinde de vreo instanta ci de clasa
        // (cititi ce inseamna o variabila static - POO si Java)
        public static Creator<Student> CREATOR = new Creator<Student>() {
            @Override
            public Student createFromParcel(Parcel source) {
                return new Student(source);
            }
    
            @Override
            public Student[] newArray(int size) {
                return new Student[size];
            }
        };
    
        @Override
        public int describeContents() {
            return 0;
        }
    
        @Override
        public void writeToParcel(Parcel dest, int flags) {
            //ordinea de scriere in fisier trebuie respectata si la citire
            dest.writeString(name);
            dest.writeInt(age);
            dest.writeString(DateConverter.fromDate(enrollmentDate));
            dest.writeString(studyType.name());
            dest.writeString(faculty);
        }
    }

### Adaugarea unui obiect de tip Student pe Intent
    intent.putExtra(ADD_STUDENT_KEY, student);
### Citirea unui obiect de tip Student din Intent
    Student student = result.getData().getParcelableExtra(AddActivity.ADD_STUDENT_KEY);