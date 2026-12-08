# Motor de căutare semantică și hibridă pentru anunțuri de cazare folosind MongoDB Atlas

## 1. Descrierea proiectului

Proiectul urmărește dezvoltarea unui motor de căutare semantică și hibridă pentru anunțuri de cazare, utilizând MongoDB Atlas și setul de date `sample_airbnb`.

Sistemul permite identificarea anunțurilor relevante pe baza unor interogări formulate în limbaj natural. Spre deosebire de căutarea tradițională bazată exclusiv pe potrivirea cuvintelor, căutarea semantică utilizează reprezentări vectoriale (embeddings) pentru a identifica similaritatea de sens dintre interogare și descrierile anunțurilor.

Proiectul compară mai multe metode de căutare și analizează relevanța rezultatelor, timpul de execuție și comportamentul căutării vectoriale exacte și aproximative.

## 2. Obiective

- Explorarea și pregătirea datelor din colecția Airbnb.
- Generarea reprezentărilor vectoriale pentru anunțurile de cazare.
- Implementarea căutării lexicale folosind BM25.
- Implementarea căutării semantice folosind embeddings.
- Configurarea și utilizarea MongoDB Atlas Vector Search.
- Implementarea căutării hibride prin combinarea rezultatelor lexicale și semantice.
- Compararea căutării exacte cu cea aproximativă (ANN).
- Implementarea unei căutări pe bază de prag de similaritate (Range Search).
- Evaluarea metodelor în funcție de relevanță și timp de execuție.

## 3. Tehnologii și biblioteci utilizate

- **Python** – limbajul de programare.
- **MongoDB Atlas** – stocarea datelor și căutarea vectorială.
- **PyMongo** – conectarea și interogarea bazei de date.
- **Sentence Transformers** – generarea embeddings.
- **Nomic Embed Text v1** – modelul utilizat pentru reprezentările vectoriale.
- **NumPy** – manipularea vectorilor și a matricelor.
- **Pandas** – prelucrarea și analiza rezultatelor.
- **Scikit-learn** – calculul similarității cosinus.
- **rank-bm25** – implementarea căutării lexicale BM25.
- **Matplotlib** – generarea graficelor.
- **Jupyter Notebook** – dezvoltarea și documentarea experimentelor.

## 4. Setul de date

Proiectul utilizează setul de date `sample_airbnb`, colecția `listingsAndReviews`, disponibil în MongoDB Atlas.

Datele conțin informații despre anunțurile de cazare, precum:
- numele și descrierea proprietății;
- tipul proprietății;
- tipul camerei;
- facilitățile disponibile;
- prețul;
- informațiile despre adresă.

În colecția originală au fost identificate 5.555 de documente.

Pentru experimentele de căutare semantică au fost selectate 5.297 de anunțuri care aveau un rezumat disponibil.

## 5. Arhitectura căutării semantice

Pentru reprezentarea vectorială a anunțurilor a fost utilizat modelul `nomic-ai/nomic-embed-text-v1`, care generează embeddings cu 768 de dimensiuni.

Au fost utilizate prefixele recomandate pentru cele două tipuri de intrări:
- `search_document:` pentru documentele indexate;
- `search_query:` pentru interogările utilizatorilor.

Vectorii generați au fost stocați într-o colecție separată, `airbnb_semantic_search`, în MongoDB Atlas.

A fost configurat un index vectorial numit `vector_index_airbnb`, cu următoarele caracteristici:
- câmp vectorial: `embedding`;
- dimensiune: 768;
- măsură de similaritate: cosine.

## 6. Metode de căutare implementate

### 6.1. Căutare lexicală – BM25

BM25 identifică anunțurile relevante pe baza termenilor prezenți în interogare și în textele anunțurilor.

Această metodă este utilă pentru potrivirea cuvintelor-cheie, dar poate avea dificultăți atunci când utilizatorul formulează o cerere folosind expresii diferite de cele din descrierea anunțului.

### 6.2. Căutare semantică – MongoDB Atlas Vector Search

Căutarea semantică transformă interogarea utilizatorului într-un embedding și îl compară cu vectorii anunțurilor.

MongoDB Atlas Vector Search returnează anunțurile cu cele mai apropiate reprezentări vectoriale, folosind similaritatea cosinus.

### 6.3. Căutare hibridă – Reciprocal Rank Fusion

Căutarea hibridă combină rezultatele BM25 și ale căutării semantice.

Pentru combinarea clasamentelor a fost utilizată metoda Reciprocal Rank Fusion (RRF), care acordă scoruri în funcție de poziția fiecărui rezultat în listele generate de cele două metode.

### 6.4. Căutare exactă și aproximativă (ANN)

Au fost analizate două abordări:
- **Exact Search** – calcularea similarității cosinus pentru toți vectorii încărcați în memoria locală.
- **Approximate Nearest Neighbors (ANN)** – utilizarea MongoDB Atlas Vector Search pentru identificarea aproximativă a celor mai apropiați vectori.

Pentru o interogare de test, cele două metode au returnat aceleași cinci rezultate, obținând un Recall@5 de 100%.

Această valoare este specifică interogării testate și nu reprezintă o garanție pentru toate interogările.

### 6.5. Range Search

A fost implementată și o căutare care selectează rezultatele pe baza unui prag minim de similaritate.

Într-un experiment, folosind pragul de 0,80, au fost identificate 24 de rezultate din setul de candidați returnat de căutarea vectorială.

Filtrarea a fost aplicată după recuperarea candidaților ANN, deci rezultatele nu reprezintă o căutare exhaustivă a tuturor documentelor din colecție care depășesc pragul.

## 7. Evaluarea experimentală

Evaluarea relevanței a fost realizată manual pentru cinci interogări de test și primele cinci rezultate ale fiecărei metode.

Au fost utilizate trei niveluri de relevanță:
- **2** – rezultat complet relevant;
- **1** – rezultat parțial relevant;
- **0** – rezultat irelevant.

În total au fost realizate 75 de evaluări manuale.

### 7.1. Compararea relevanței

Rezultatele medii obținute în evaluarea celor cinci interogări:

| Metodă | Scor mediu de relevanță |
|---|---:|
| Atlas Vector Search | 0,70 |
| BM25 | 0,58 |
| Hybrid RRF | 0,64 |

Valorile reprezintă media scorurilor de relevanță acordate manual rezultatelor, pe o scară de la 0 la 2, normalizată la intervalul 0–1.

În acest experiment, Atlas Vector Search a obținut cel mai mare scor mediu de relevanță. Căutarea hibridă a avut rezultate intermediare, iar BM25 a obținut un scor mediu mai mic.

Precision@5 mediu a fost:
- Atlas Vector Search: 1,00;
- BM25: 0,88;
- Hybrid RRF: 0,92.

Precision@5 consideră relevante atât rezultatele complet relevante, cât și pe cele parțial relevante.

**Grafic:** `results/final/comparatie_metode.png`

### 7.2. Compararea timpilor de execuție

Timpii medii măsurați pentru cele trei metode:

| Metodă | Timp mediu |
|---|---:|
| BM25 | 8,92 ms |
| Atlas Vector Search | 65,03 ms |
| Hybrid RRF | 92,38 ms |

Măsurătorile includ generarea embedding-ului pentru interogare și operațiile specifice fiecărei metode. Pentru căutarea hibridă sunt incluse ambele căutări și combinarea rezultatelor.

**Grafic:** `results/final/comparatie_timpi.png`

Timpii depind de mediul de execuție, conexiunea la baza de date și condițiile experimentului.

### 7.3. Exact Search versus ANN

Pentru o interogare de test, rezultatele au fost:

| Metodă | Timp mediu | Recall@5 |
|---|---:|---:|
| Exact Search | 31,54 ms | 1,00 |
| Atlas ANN | 65,03 ms | 1,00 |

În testul efectuat, ambele metode au identificat aceleași cinci rezultate.

Timpii nu reprezintă o comparație perfect echivalentă: Exact Search a fost calculat local, în memorie, în timp ce ANN a fost executat în MongoDB Atlas, prin conexiune la distanță. Prin urmare, diferența include și costul comunicării cu baza de date.

**Fișier:** `results/final/comparatie_exact_ann.csv`

### 7.4. Limitările evaluării

Evaluarea manuală a utilizat cinci interogări și un set restrâns de rezultate. Scorurile reflectă aprecierea relevanței pentru aceste exemple și nu pot fi generalizate automat la toate interogările posibile.

Pentru o evaluare mai robustă ar fi necesare mai multe interogări, un set de relevanță mai amplu și repetarea măsurătorilor în condiții controlate.

## 8. Structura proiectului

```text
mongodb-semantic-search-airbnb/
│
├── .env
├── .env.example
├── .gitignore
├── requirements.txt
├── README.md
│
├── notebooks/
│   └── 01_explorare_date.ipynb
│
└── results/
    ├── final/
    │   ├── comparatie_exact_ann.csv
    │   ├── comparatie_metode.png
    │   ├── comparatie_timpi.png
    │   ├── distributie_range_search.png
    │   ├── evaluare_relevanta.csv
    │   ├── rezultate_range_search.csv
    │   └── timpi_comparatie.csv
    │
    └── preliminary/
        ├── comparatie_finala.csv
        ├── comparatie_precision_at_5.png
        ├── evaluare_atlas_vector_search.csv
        ├── evaluare_detaliata.csv
        ├── timpi_atlas_vector_search.csv
        └── timpi_executie.csv
```

Fișierele din `results/preliminary/` conțin experimente și evaluări preliminare, păstrate separat de rezultatele utilizate în analiza finală.

## 9. Instalare și configurare

### 9.1. Clonarea repository-ului

```bash
git clone https://github.com/StefanFloroiu/mongodb-semantic-search-airbnb.git
cd mongodb-semantic-search-airbnb
```

### 9.2. Crearea mediului virtual

Pentru Windows:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 9.3. Instalarea bibliotecilor

```bash
pip install -r requirements.txt
```

### 9.4. Configurarea conexiunii MongoDB Atlas

Se creează un fișier `.env` în directorul principal al proiectului, pornind de la `.env.example`.

Fișierul `.env` trebuie să conțină:

```text
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-url>/?retryWrites=true&w=majority
DATABASE_NAME=sample_airbnb
COLLECTION_NAME=listingsAndReviews
```

Valorile dintre paranteze trebuie înlocuite cu datele proprii de conectare.

**Important:** fișierul `.env` conține date private și nu trebuie încărcat pe GitHub. Acesta este exclus din repository prin `.gitignore`.

### 9.5. Rularea notebook-ului

Se deschide proiectul în Visual Studio Code, se selectează kernel-ul mediului virtual `.venv` și se rulează notebook-ul:

`notebooks/01_explorare_date.ipynb`

Pentru reproducerea experimentelor sunt necesare:
- un cluster MongoDB Atlas accesibil;
- setul de date `sample_airbnb`;
- colecția și indexul vectorial configurate conform secțiunii 5;
- fișierul `.env` configurat corect.

Modelul Nomic poate necesita descărcarea fișierelor sale de pe Hugging Face la prima utilizare.

## 10. Autor

**Ștefan Floroiu**

Proiect realizat în cadrul cursului „Baze de date, de la NoSQL la Vector DBs (BDNSV)”.

## 11. Bibliografie și resurse tehnice

- [MongoDB Atlas Vector Search](https://www.mongodb.com/docs/atlas/atlas-vector-search/)
- [MongoDB Vector Search](https://www.mongodb.com/docs/atlas/atlas-vector-search/vector-search-stage/)
- [Sentence Transformers](https://www.sbert.net/)
- [Nomic Embed](https://huggingface.co/nomic-ai/nomic-embed-text-v1)
- [BM25 – rank-bm25](https://github.com/dorianbrown/rank_bm25)
- [Scikit-learn – cosine similarity](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.cosine_similarity.html)
- [Reciprocal Rank Fusion](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf)
