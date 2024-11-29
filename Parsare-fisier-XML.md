Scopul acestui tutorial este de a va prezenta o modalitate de parsare a fisierelor de tip XML 

### ℹ️ Sursa utilizata 

Fisierul xml utilizat in implementarea acestui parsator este disponibil [aici](https://github.com/alexandrudita/dam/blob/master/diverse/xml/dam.xml).

### ⚒️ Implementare

1. Deschiderea fisierul xml si analiza acestuia. 
2. Extragerea claselor Java asociate componentelor din xml. Pentru xml-ul de mai sus acestea sunt: [Product](https://github.com/alexandrudita/dam/blob/master/diverse/xml/Product.java), [Item](https://github.com/alexandrudita/dam/blob/master/diverse/xml/Item.java) si [Premium](https://github.com/alexandrudita/dam/blob/master/diverse/xml/Premium.java).
3. Definirea unei clase responsabila cu conversia xml-ului in clasele definite la punctul 2. In cazul exemplului curent, aceasta clasa se numeste PremiumParser.
4. Definirea metodei de parsare si utilizarea claselor specializate pentru realizarea conversiei. Continutul clasei PremiumParser este disponibil [aici](https://github.com/alexandrudita/dam/blob/master/diverse/xml/PremiumParser.java)
5. Cititi cu atentie comentariile din codul copiat anterior.