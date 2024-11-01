### ⚒️ Implementare
1. Click dreapta pe folder-ul res -> New -> Android Resource Directory -> Resource type: menu
2. Click dreapta pe folderul menu(aflat in res) -> New -> Menu resource file -> in File name introduceti numele fisierului
3. In fisierul creat anterior adaugati item-urile dorite.
4. In clasa Java asociata activitatii se suprascrie metoda onCreateOptionsMenu (CTRL+O pentru cautarea metodei si suprascrierea ei in clasa)
5. In onCreateOptionsMenu: getMenuInflater().inflate(<calea catre fisierul din res/menu>, menu);