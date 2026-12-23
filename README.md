

Dataset: https://drive.google.com/drive/folders/1wqUUXHiIzMHGnOgqezpQDQyDzJ8fzXOm?usp=drive_link

Procesirani Dataset: https://drive.google.com/drive/u/1/folders/1bZ_MQb7dwT5PXyDrud7DZDt8hNP6fE7v

# Model dubokog učenja za analizu mrežnih napada
 
### Identifikacija i klasifikacija mrežnih napada na UNSW-NB15 datasetu
 
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow%20%2F%20Keras-deep%20learning-orange)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-f7931e)
![XGBoost](https://img.shields.io/badge/XGBoost-boosting-green)
![Dataset](https://img.shields.io/badge/Dataset-UNSW--NB15-lightgrey)
 
Timski projekat iz predmeta **Metode primjene vještačke inteligencije**. Cilj projekta je razviti i uporediti modele koji mrežni saobraćaj klasifikuju kao **normalan** ili **napad** (binarna klasifikacija nad kolonom `label`). Projekat obuhvata kompletan tok rada: eksploratornu analizu podataka (EDA), čišćenje i transformaciju bez curenja podataka, četiri serije eksperimenata (klasično mašinsko učenje, MLP, 1D-CNN / CNN-LSTM i autoencoder) i statistički utemeljeno poređenje svih modela.
 
---
 
## Sadržaj
 
1. [Ključni rezultati](#ključni-rezultati)
2. [Dataset](#dataset)
3. [Struktura projekta](#struktura-projekta)
4. [Instalacija i pokretanje](#instalacija-i-pokretanje)
5. [Pipeline pripreme podataka](#pipeline-pripreme-podataka)
6. [Eksperimenti](#eksperimenti)
7. [Finalni rezultati](#finalni-rezultati)
8. [Diskusija i zaključci](#diskusija-i-zaključci)
9. [Ograničenja i naredni koraci](#ograničenja-i-naredni-koraci)
10. [Dokumentacija](#dokumentacija)
11. [Tim](#tim)
 
---
 
## Ključni rezultati
 
| | |
|---|---|
| **Najbolji F1 / tačnost / odziv** | Random Forest: F1 0,8928, tačnost 86,94 %, odziv 98,74 % |
| **Najveći ROC-AUC** | CNN-LSTM: 0,9826 |
| **Najmanje lažnih alarma (supervizovani)** | XGBoost: FPR 27,43 %, uz najkraći trening (14,8 s) |
| **Najstabilniji model** | MLP: std tačnosti i F1 0,0006, 54.529 parametara, 2,1 µs po zapisu |
| **Najmanje lažnih alarma (ukupno)** | Autoencoder sa pragom p95: FPR 12,03 %, preciznost 88,87 % |
 
**Glavni zaključak:** svih pet supervizovanih modela dostiže praktično istu granicu kvaliteta (ROC-AUC ≈ 0,98, tačnost ≈ 86 %). Tu granicu određuju **podaci**, a ne izbor arhitekture. Složeniji modeli (CNN, CNN-LSTM) su sporiji, veći i manje stabilni, a ne donose praktično bolju detekciju.
 
---
 
## Dataset
 
**UNSW-NB15** je skup podataka koji je kreirao Australian Centre for Cyber Security (ACCS) na UNSW. Sadrži realističan savremeni mrežni saobraćaj, sa normalnim aktivnostima i sintetički generisanim napadima.
 
| Fajl | Opis |
|---|---|
| `UNSW_NB15_training-set.csv` | Zvanični trening skup: 175.341 zapis |
| `UNSW_NB15_testing-set.csv` | Zvanični test skup: 82.332 zapisa |
| `UNSW-NB15_1.csv` … `UNSW-NB15_4.csv` | Sirovi podaci: ~2,54 miliona zapisa, bez zaglavlja |
| `NUSW-NB15_features.csv` | Opis svih 49 atributa |
 
**Ciljne varijable**
 
- `label`: 0 = normalan saobraćaj, 1 = napad (**glavni target**)
- `attack_cat`: tip napada. Koristi se samo za analizu grešaka po kategorijama.
 
**Kategorije napada (9):** Fuzzers, Analysis, Backdoor, DoS, Exploits, Generic, Reconnaissance, Shellcode, Worms.
 
> Dataset nije uključen u repozitorij zbog veličine. Preuzmite ga sa [zvanične stranice UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset) i smjestite CSV fajlove u folder `data/` (vidi strukturu ispod).
 
---
 
## Struktura projekta
 
> **Napomena:** projekat postoji na dva mjesta, i struktura nije ista. Na **Google Drive-u** su kompletni podaci, međurezultati i dokumentacija. U **GitHub repozitoriju** su samo notebook-i i ovaj README, bez podataka i izlaznih fajlova.
 
### Struktura na Google Drive-u
 
```text
.
├── data/                                   # Originalni CSV fajlovi (nisu u repozitoriju)
│   ├── UNSW_NB15_training-set.csv
│   ├── UNSW_NB15_testing-set.csv
│   ├── UNSW-NB15_1.csv … UNSW-NB15_4.csv
│   └── NUSW-NB15_features.csv
│
├── notebooks/
│   ├── 01_EDA.ipynb                        # Eksploratorna analiza (poglavlja 1–6)
│   ├── 02_Data_Cleaning_Transformation.ipynb  # Čišćenje i transformacija (poglavlje 7)
│   ├── 03_Klasicni_ML.ipynb                # Eksperiment 1: Random Forest i XGBoost (8.1)
│   ├── 04_MLP.ipynb                        # Eksperiment 2: duboka neuronska mreža (8.2)
│   ├── 05_CNN_CNN-LSTM.ipynb               # Eksperiment 3: 1D-CNN i CNN-LSTM (8.3)
│   ├── 06_Autoencoder.ipynb                # Eksperiment 4: detekcija anomalija (8.4)
│   └── 07_Poredjenje_modela.ipynb          # Finalno poređenje (poglavlje 9)
│
├── Processed/                              # Izlaz notebook-a 02: X/y za train, val i test,
│                                           # lista feature-a, težine klasa, scaler
│
├── results/                                # Rezultati eksperimenata
│   ├── exp2_tabela_8_6_serije.csv          # Serije hiperparametara MLP-a
│   ├── exp2_finalna_konfiguracija.json     # Finalna konfiguracija MLP-a
│   ├── exp4_finalna_konfiguracija.json     # Finalna konfiguracija autoencoder-a
│   └── figures/                            # Grafici korišteni u dokumentaciji
│
├── docs/
│   └── Projektna_dokumentacija.pdf         # Kompletna dokumentacija (80 stranica)
│
├── requirements.txt
└── README.md
```
 
### Struktura u GitHub repozitoriju
 
```text
.
├── EDA.ipynb                       # Eksploratorna analiza (poglavlja 1–6)
├── Cleaning_Transformation.ipynb   # Čišćenje i transformacija (poglavlje 7)
├── 03a_Exp1_RF_XGBoost.ipynb       # Eksperiment 1: Random Forest i XGBoost (8.1)
├── MLP.ipynb                       # Eksperiment 2: duboka neuronska mreža (8.2)
├── 03c_Exp3_CNN_(2).ipynb          # Eksperiment 3: 1D-CNN i CNN-LSTM (8.3)
├── 03d_Exp4_Autoencoder.ipynb      # Eksperiment 4: autoencoder i nepoznati napad (8.4)
└── README.md
```
 
**Veza između notebook-a na GitHub-u i na Drive-u**
 
| GitHub repozitorij | Google Drive | Poglavlje dokumentacije |
|---|---|---|
| `EDA.ipynb` | `01_EDA.ipynb` | 1–6 |
| `Cleaning_Transformation.ipynb` | `02_Data_Cleaning_Transformation.ipynb` | 7 |
| `03a_Exp1_RF_XGBoost.ipynb` | `03_Klasicni_ML.ipynb` | 8.1 |
| `MLP.ipynb` | `04_MLP.ipynb` | 8.2 |
| `03c_Exp3_CNN_(2).ipynb` | `05_CNN_CNN-LSTM.ipynb` | 8.3 |
| `03d_Exp4_Autoencoder.ipynb` | `06_Autoencoder.ipynb` | 8.4 |
 
> Folderi `data/`, `Processed/` i `results/` nisu u GitHub repozitoriju. Notebook-i su pravljeni u Google Colab-u i očekuju te foldere na Google Drive-u. Za pokretanje iz repozitorija potrebno je preuzeti dataset i pripremljene podatke (`Processed/`) i prilagoditi putanje u notebook-ima.
 
---
 
## Instalacija i pokretanje
 
### 1. Kloniranje i okruženje
 
```bash
git clone <URL-repozitorija>
cd <naziv-repozitorija>
 
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```
 
### 2. Zavisnosti
 
```text
numpy
pandas
scikit-learn
xgboost
tensorflow
matplotlib
seaborn
jupyter
```
 
Za CNN-LSTM se preporučuje GPU. LSTM sloj je namjerno ostavljen sa podrazumijevanim postavkama (`tanh`, bez `recurrent_dropout`), jer Keras samo tada koristi brzu cuDNN implementaciju.
 
### 3. Redoslijed izvršavanja
 
1. Preuzmite dataset u `data/`.
2. Pokrenite `01_EDA.ipynb` (opcionalno, samo analiza).
3. Pokrenite `02_Data_Cleaning_Transformation.ipynb`. On pravi pripremljene skupove u `Processed/`.
4. Pokrenite notebook-e eksperimenata `03`–`06` bilo kojim redoslijedom. Svi čitaju iste fajlove iz `Processed/`.
5. Pokrenite `07_Poredjenje_modela.ipynb` za Tabelu 9.1 i finalne grafike.
 
### 4. Ključne postavke
 
| Parametar | Podrazumijevano | Značenje |
|---|---|---|
| `RANDOM_STATE` | `42` | Reproducibilnost podjele i treninga |
| `DROP_DUPLICATES` | `True` | Uklanjanje duplikata iz train skupa. Sa `False` dobija se originalni train skup (68 % napada). |
 
---
 
## Pipeline pripreme podataka
 
```mermaid
flowchart LR
    A[Train CSV<br/>175.341] --> B[Čišćenje<br/>kolone, tipovi, stringovi]
    B --> C[Uklanjanje duplikata<br/>i kontradikcija<br/>→ 100.811]
    C --> D[Stratifikovana podjela<br/>85 % / 15 %]
    D --> E[Fit transformacija<br/>samo na train]
    E --> F[Train 85.689<br/>Val 15.122]
    T[Test CSV<br/>82.332] --> G[Ista transformacija<br/>bez izmjena zapisa]
    E -.parametri.-> G
    G --> H[Test 82.332]
```
 
Svaka odluka proizlazi iz nalaza EDA analize. Najvažnije pravilo je **nema curenja podataka**: svaki korak koji nešto "uči" iz podataka (medijane, rijetke kategorije, korelacije, scaler) koristi isključivo train skup.
 
| Korak | Odluka | Obrazloženje |
|---|---|---|
| Kolona `id` | Uklonjena | Redni broj zapisa ne opisuje saobraćaj. |
| `is_ftp_login` | Binarizovan (> 0 → 1) | Vrijednosti 2 i 4 su greška u datasetu (korelacija 0,9989 sa `ct_ftp_cmd`). |
| Duplikati i kontradiktorni zapisi | Uklonjeni iz train skupa (74.530 zapisa) | Sprečava pamćenje ponovljenih obrazaca i preklapanje train/val. Test se ne mijenja. |
| Podjela | Train 85 % / Val 15 %, stratifikovano po `attack_cat` | Rijetke kategorije (Worms, Shellcode) proporcionalno zastupljene. |
| Rijetke kategorije | < 0,5 % train skupa → `other` | Manje kolona, otpornost na nepoznate kategorije (npr. `state` CLO/ACC u testu). |
| Enkodiranje | One-Hot: 3 kolone → 18 binarnih kolona | Label Encoding bi uveo nepostojeći poredak (tcp < udp). |
| Redundantni atributi | Iz parova sa \|r\| > 0,95 uklonjeno 6 atributa | `sloss`, `dbytes`, `is_ftp_login`, `swin`, `dloss`, `spkts` |
| Mutual Information | Prag 0,001, nijedan atribut ispod praga | Mjeri i nelinearne veze sa klasom. |
| Outlier-i | Nisu brisani, `log1p` na 27 iskošenih atributa (skewness > 1) | U NIDS kontekstu outlier-i su često upravo napadi. |
| Skaliranje | `RobustScaler` (std kao rezerva kada je IQR = 0) | Medijana i IQR nisu osjetljivi na ekstremne vrijednosti. |
| Neuravnoteženost | `class_weight='balanced'`, bez SMOTE | Sintetički zapisi ne moraju predstavljati realne konekcije. |
| Finalna provjera | `assert`: redoslijed kolona, NaN/inf, oblik X/y, vrijednosti labele | Tihe greške daju pogrešne rezultate bez upozorenja. |
 
**Rezultat:** 51 ulazni atribut (33 numerička i 18 one-hot).
 
| Skup | Zapisa | Napad (%) |
|---|---:|---:|
| Train | 85.689 | 48,76 |
| Validation | 15.122 | 48,75 |
| Test (zvanični, nepromijenjen) | 82.332 | 55,06 |
 
---
 
## Eksperimenti
 
U svim eksperimentima važe ista pravila, da bi rezultati bili uporedivi:
 
- **Jedan parametar po seriji.** U svakoj seriji mijenja se samo jedan hiperparametar, pa se razlika može pripisati upravo njemu.
- **Izbor po val ROC-AUC.** AUC ne zavisi od praga, pa se porede sami modeli.
- **Pravilo jednostavnosti.** Od konfiguracija čiji je val AUC najviše 0,001 ispod najboljeg bira se ona sa najmanje parametara.
- **Prag odluke se bira na validaciji** (maksimalan F1), a ne fiksno na 0,5.
- **Test skup se koristi samo jednom**, za finalnu evaluaciju.
- **Ponavljanje sa više seed-ova.** Izvještava se prosjek ± standardna devijacija.
 
### Eksperiment 1: Klasično mašinsko učenje (8.1)
 
Random Forest i XGBoost kao referentni (baseline) modeli za tabelarne podatke.
 
### Eksperiment 2: Duboka neuronska mreža, MLP (8.2)
 
Glavni model projekta.
 
- **Arhitektura:** Dense 256 → 128 → 64 → 1 (sigmoid), ReLU, Dropout 0,3, bez BatchNorm-a
- **Trening:** Adam (lr 0,001), binary cross-entropy, batch 512, težine klasa (0: 0,9757, 1: 1,0255)
- **Callback-ovi:** EarlyStopping po `val_auc` (strpljenje 10, vraćanje najboljih težina), ReduceLROnPlateau (faktor 0,5, strpljenje 4, min 1e-5)
- **Serije A–F:** arhitektura, Dropout, BatchNorm, stopa učenja, težine klasa i veličina paketa, ukupno 17 konfiguracija
- **Nalaz:** svih 17 konfiguracija ima val AUC između 0,9808 i 0,9824. Taj raspon je manji od varijacije između pokretanja, pa je model otporan na izbor hiperparametara.
- **Finalni model:** 54.529 parametara, ROC-AUC 0,9808, odziv 98,26 % na testu
 
### Eksperiment 3: 1D-CNN i CNN-LSTM (8.3)
 
Pitanje eksperimenta: da li konvolucija i rekurentni slojevi donose prednost na tabelarnim podacima?
 
- Ulaz se preoblikuje u `(n, 51, 1)`.
- **Serije A–D:** veličina kernela (3/5/7), filteri (32-64 / 64-128 / 64-128-256), sa i bez LSTM-a, i redoslijed atributa (originalni / po korelaciji / nasumični).
- **Finalni CNN:** filteri (64, 128, 256), kernel 3, Dense 64, Dropout 0,3; 141.825 parametara
- **Finalni CNN-LSTM:** ista konfiguracija + LSTM(64); 211.713 parametara
- **Nalaz:** redoslijed po korelaciji nije bolji od nasumičnog. Atributi nemaju prirodno susjedstvo, pa konvolucija nema prednost nad MLP-om.
 
### Eksperiment 4: Autoencoder i test nepoznatog napada (8.4)
 
**Dio A: detekcija anomalija.** Autoencoder je treniran **samo na normalnom saobraćaju** (43.911 zapisa), a napad se prepoznaje po grešci rekonstrukcije (MSE).
 
- **Arhitektura:** enkoder 64 → 32 → 16, bottleneck 8, simetričan dekoder; 12.187 parametara
- **Dva praga:** maksimalan F1 na validaciji, i 95. percentil greške na normalnom saobraćaju (p95)
- **Nalaz:** manja greška rekonstrukcije ne znači bolju detekciju. Mreža koja sve rekonstruiše dobro, rekonstruiše dobro i napade.
 
**Dio B: test nepoznatog napada.** MLP je treniran bez jedne kategorije napada (zero-day simulacija).
 
| Kategorija | MLP (vidio) | MLP (nije vidio) | AE (max F1) | AE (p95) |
|---|---:|---:|---:|---:|
| Fuzzers: otkriveno | 89,3 % | 49,9 % | 75,2 % | 38,5 % |
| Fuzzers: FPR | 28,3 % | 8,5 % | 36,1 % | 12,0 % |
| DoS: otkriveno | 99,1 % | 99,0 % | 98,3 % | 84,2 % |
| DoS: FPR | 28,3 % | 31,0 % | 36,1 % | 12,0 % |
 
- Autoencoder na UNSW-NB15 ne otkriva nepoznate Fuzzers napade bolje od MLP-a koji ih nije vidio.
- Kategorija Fuzzers je glavni izvor lažnih alarma supervizovanih modela. Bez nje FPR MLP-a pada sa 28,3 % na 8,5 %.
 
---
 
## Finalni rezultati
 
Zvanični test skup (82.332 zapisa), prosjek ± standardna devijacija preko više seed-ova.
 
| Model | Tačnost | Preciznost | Odziv | F1 | ROC-AUC | FPR | Trening (s) |
|---|---|---|---|---|---|---|---|
| Random Forest | **0,8694** ± 0,0019 | **0,8147** ± 0,0029 | **0,9874** ± 0,0011 | **0,8928** ± 0,0013 | 0,9811 ± 0,0001 | 0,2751 ± 0,0056 | 60,8 ± 0,7 |
| XGBoost | 0,8663 ± 0,0021 | 0,8142 ± 0,0029 | 0,9811 ± 0,0007 | 0,8899 ± 0,0015 | 0,9803 ± 0,0003 | 0,2743 ± 0,0054 | **14,8** ± 0,2 |
| MLP | 0,8631 ± 0,0006 | 0,8094 ± 0,0018 | 0,9826 ± 0,0033 | 0,8877 ± 0,0006 | 0,9808 ± 0,0004 | 0,2834 ± 0,0041 | 64,6 ± 1,1 |
| 1D-CNN | 0,8572 ± 0,0094 | 0,8008 ± 0,0114 | 0,9862 ± 0,0008 | 0,8839 ± 0,0068 | 0,9809 ± 0,0015 | 0,3008 ± 0,0215 | 112,6 ± 28,1 |
| CNN-LSTM | 0,8671 ± 0,0147 | 0,8124 ± 0,0213 | **0,9874** ± 0,0069 | 0,8912 ± 0,0101 | **0,9826** ± 0,0009 | 0,2801 ± 0,0411 | 79,8 ± 12,0 |
| Autoencoder (max F1) | 0,8056 ± 0,0026 | 0,7617 ± 0,0026 | 0,9413 ± 0,0029 | 0,8420 ± 0,0020 | 0,9152 ± 0,0024 | 0,3608 ± 0,0054 | 73,9 ± 18,6 |
| Autoencoder (p95) | 0,8267 ± 0,0122 | **0,8887** ± 0,0101 | 0,7834 ± 0,0196 | 0,8326 ± 0,0130 | 0,9152 ± 0,0024 | **0,1203** ± 0,0118 | 73,9 ± 18,6 |
 
**Pravilo tumačenja:** razlika između dva modela smatra se *stvarnom* samo ako je veća od standardne devijacije **oba** modela. Manja razlika može nastati i ponovnim treniranjem istog modela.
 
| Model | Parametara | Predikcija po zapisu |
|---|---:|---:|
| MLP | 54.529 | 2,1 µs |
| 1D-CNN | 141.825 | 3,6 µs |
| CNN-LSTM | 211.713 | 6,9 µs |
| Autoencoder | 12.187 | n/a |
 
---
 
## Diskusija i zaključci
 
**1. Supervizovani modeli daju gotovo iste rezultate.** Ansambli stabala, MLP, CNN i CNN-LSTM postižu ROC-AUC 0,980–0,983. Kada potpuno različiti modeli stanu na istu granicu, granica dolazi od podataka:
 
- svi dobijaju isti ulaz i istu proceduru izbora praga,
- atributi `sttl` i `ct_state_ttl` nose izrazito jak signal, dijelom kao artefakt generisanja dataseta, pa većinu napada razdvajaju jednostavna pravila,
- preostale greške su iste kod svih modela: Fuzzers liče na normalan saobraćaj, a dio normalnog saobraćaja u testu liči na napade.
 
**2. Visok AUC, a ipak 27–30 % lažnih alarma.** AUC mjeri rangiranje, a FPR zavisi od praga. Prag je biran na validaciji, koja ima distribuciju train skupa. U testu 41 % normalnih zapisa ima `sttl = 254`, a u train skupu samo 20 %, gdje je ta vrijednost tipična za napade. Zbog tog **pomaka distribucije** prag se ne prenosi dobro na test.
 
**3. Izbor praga je ključna praktična odluka.** Isti autoencoder sa pragom p95 ima tri puta manje lažnih alarma nego sa pragom po F1 (12,03 % prema 36,08 %). Izbor zavisi od namjene sistema: šta je skuplje, propušten napad ili lažni alarm.
 
**4. Veća složenost se ne isplati.** Modeli zasnovani na stablima nude najbolji omjer kvaliteta i cijene. Među neuronskim mrežama MLP je najmanji, najbrži i najstabilniji. CNN i CNN-LSTM su sporiji, veći i manje stabilni, bez praktično bolje detekcije.
 
**5. Autoencoder je dopuna, a ne zamjena.** Ne treba oznake napada i daje predvidiv broj lažnih alarma, ali slabije razlikuje napade koji liče na normalan saobraćaj (Shellcode, Reconnaissance, Fuzzers).
 
---
 
## Ograničenja i naredni koraci
 
- **Pomak distribucije train → test** (posebno `sttl = 254`) ograničava prenosivost praga.
- **Ablacija bez `sttl` i `ct_state_ttl`**, da se provjeri koliko modeli zavise od artefakta dataseta.
- **Izbor praga za unaprijed zadanu stopu lažnih alarma**, umjesto maksimalnog F1.
- **Kombinacija MLP + autoencoder**: alarm samo kada se oba modela slože, ili autoencoder kao drugi filter.
- **Poseban tretman kategorija koje liče na normalan saobraćaj**, prije svega Fuzzers.
- **Multiklasna klasifikacija** po `attack_cat` (težine za 10 kategorija su već izračunate).
 
---
 
## Dokumentacija
 
Kompletna projektna dokumentacija (bosanski jezik) obuhvata:
 
| Poglavlje | Sadržaj |
|---|---|
| 1 | Uvod i opis dataseta |
| 2–3 | Učitavanje dataseta, osnovna statistika i struktura |
| 4–5 | Distribucija ciljne varijable i kategorija napada |
| 6 | Analiza numeričkih i kategoričkih atributa, outlier-i (IQR), korelacije |
| 7 | Čišćenje i transformacija podataka |
| 8.1 | Klasično mašinsko učenje |
| 8.2 | Duboka neuronska mreža (MLP) |
| 8.3 | Konvolucijska mreža (1D-CNN i CNN-LSTM) |
| 8.4 | Autoencoder za detekciju anomalija i test nepoznatog napada |
| 9 | Diskusija rezultata |
 
---
 
## Tim
 
| Student | Broj indeksa |
|---|---|
| Kerim Fadžan | 2343/2025 |
| Berin Mujkić | 2342/2025 |
| Lejla Ahmethodžić | 2425/2025 |
| Vedad Hajrić | 2391/18840 |
 
**Profesor:** doc. dr. Kenan Šehić
**Predmet:** Metode primjene vještačke inteligencije
**Sarajevo, 2026.**
 
---
 
## Reference
 
- Moustafa, N., & Slay, J. (2015). *UNSW-NB15: a comprehensive data set for network intrusion detection systems (UNSW-NB15 network data set).* Military Communications and Information Systems Conference (MilCIS), IEEE.
- Moustafa, N., & Slay, J. (2016). *The evaluation of Network Anomaly Detection Systems: Statistical analysis of the UNSW-NB15 data set and the comparison with the KDD99 data set.* Information Security Journal: A Global Perspective, 25(1–3), 18–31.
 
> Projekat je rađen u akademske svrhe.
 
 
