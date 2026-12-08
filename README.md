# Motor de căutare semantică și hibridă pentru anunțuri de cazare folosind MongoDB Atlas

## 1. Descrierea proiectului

Acest proiect urmărește dezvoltarea unui motor de căutare semantică și hibridă pentru anunțuri de cazare, utilizând MongoDB Atlas și colecția `listingsAndReviews` din baza de date `sample_airbnb`.

Scopul este de a permite utilizatorilor să găsească anunțuri relevante folosind descrieri formulate în limbaj natural, nu doar potriviri exacte de cuvinte.

## 2. Obiective

- Analizarea și pregătirea datelor din colecția Airbnb.
- Implementarea unei căutări lexicale bazate pe cuvinte-cheie.
- Implementarea căutării semantice folosind embeddings.
- Configurarea MongoDB Atlas Vector Search.
- Combinarea căutării lexicale și semantice într-un sistem hibrid.
- Compararea metodelor de căutare în funcție de relevanță și timp de execuție.
- Analizarea căutării exacte și a căutării aproximative (ANN).

## 3. Tehnologii utilizate

- Python
- MongoDB Atlas
- PyMongo
- Sentence Transformers
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook
- Matplotlib

## 4. Setul de date

Proiectul utilizează setul de date `sample_airbnb`, colecția `listingsAndReviews`, disponibilă în MongoDB Atlas.

## 5. Metode de căutare

Proiectul va compara trei abordări:

1. Căutare lexicală – identificarea anunțurilor pe baza cuvintelor-cheie.
2. Căutare semantică – identificarea anunțurilor pe baza similarității dintre embeddings.
3. Căutare hibridă – combinarea rezultatelor căutării lexicale și semantice.

## 6. Structura proiectului

Structura și fișierele proiectului vor fi completate pe parcursul dezvoltării.

## 7. Instalare și configurare

Instrucțiunile de instalare, configurare a conexiunii MongoDB și rulare vor fi adăugate după implementarea componentelor.

Pentru configurarea conexiunii se va utiliza un fișier `.env` local, pornind de la modelul `.env.example`.

## 8. Evaluare

Vor fi analizate:
- relevanța rezultatelor;
- timpul de răspuns;
- diferențele dintre căutarea lexicală, semantică și hibridă;
- diferențele dintre căutarea exactă și ANN.

## 9. Autor

Ștefan Floroiu

## 10. Bibliografie

Bibliografia și resursele tehnice utilizate vor fi adăugate pe parcursul proiectului.
