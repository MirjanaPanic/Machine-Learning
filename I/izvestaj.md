# Predviđanje iznadprosečne gojaznosti odraslih u gradskim oblastima SAD

Izveštaj uz [prvi_projekat.ipynb](prvi_projekat.ipynb) · Podaci za 2016. godinu

## Sažetak

Može li se na osnovu 23 zdravstvena pokazatelja prepoznati oblast u kojoj udeo gojaznih odraslih prelazi nacionalnu procenu od 29,6%? Na 100 izdvojenih gradova **HistGradientBoosting je tačno klasifikovao 4.236 od 4.774 oblasti (88,73%)**, a Random Forest 4.235 (88,71%). Modeli su se više razlikovali po vrsti grešaka nego po ukupnoj tačnosti.

U validaciji po gradovima najveću razliku napravio je izbor atributa. Kada je model koristio samo deset pokazatelja sa najjačom pojedinačnom korelacijom sa gojaznošću, prosečni ROC-AUC opao je za 0,0256, a F1 za 0,0392. Način popunjavanja praznina imao je znatno manji uticaj.

## 1. Izvor i priprema podataka

Korišćen je skup [500 Cities – Local Data for Better Health, izdanje 2018](https://www.kaggle.com/datasets/jennifersantiago/500-cities-local-data-for-better-health-2018). Izvorna tabela sadrži 810.103 reda, 24 kolone i 28 različitih zdravstvenih pokazatelja. U jednom redu nalazi se vrednost jednog pokazatelja za određenu geografsku jedinicu.

Za analizu je izabrana 2016. godina jer podaci za 2015. obuhvataju samo četiri pokazatelja i ne sadrže gojaznost. Korišćene su stope bez prilagođavanja prema starosti (*crude prevalence*), dostupne i na nivou popisnih oblasti (*census tract*).

| Korak | Broj redova | Šta predstavlja red |
|---|---:|---|
| Izvorna tabela | 810.103 | Pojedinačno merenje |
| Izbor godine i vrste stope | 682.055 | Jedan od 24 pokazatelja za oblast, grad ili SAD |
| Preoblikovanje po `UniqueID` i izbor oblasti | 28.004 | Jedna oblast u okviru grada |
| Uklanjanje redova bez poznate vrednosti `OBESITY` | 27.210 | Oblast sa poznatom ciljnom klasom |

Pre preoblikovanja izbrojano je 27.648 različitih oznaka `TractFIPS`. Tabela za modeliranje koristi drugi ključ, `UniqueID`, koji za većinu redova uključuje i oznaku grada. Zato broj redova po tom ključu ne treba poistovetiti sa brojem jedinstvenih oznaka `TractFIPS`.

Provereno je da svakom nazivu pokazatelja odgovara jedna šifra. Funkcija `pivot` pretvara šifre pokazatelja u kolone, a vrednosti preuzima iz `Data_Value`. Nacionalni red služi za određivanje praga. Za modeliranje su zadržani identifikatori dužine 11 ili 19 znakova, čime su obuhvaćene i oblasti Honolulua. Svih 794 reda bez vrednosti `OBESITY` odnosilo se na oblasti sa manje od 50 stanovnika.

## 2. Ciljna promenljiva i kvalitet podataka

Prosečna vrednost `OBESITY` među analiziranim oblastima iznosi 30,09%, medijana 29,1%, a raspon od 9,1% do 57,5%. Srednjih 50% vrednosti nalazi se između 24,0% i 35,1%. Prema pravilu 1,5 interkvartilnog raspona, granice za potencijalno odstupajuće vrednosti su 7,35% i 51,75%. Vrednosti iznad gornje granice zadržane su u analizi.

Prag za binarnu promenljivu `OBESITY_HIGH` preuzet je iz nacionalnog reda za 2016. Svaka oblast ima jednaku težinu u proseku od 30,09%, pa taj prosek može da se razlikuje od nacionalne procene.

| Klasa | Udeo gojaznih odraslih u oblasti | Broj oblasti | Udeo oblasti |
|---|---|---:|---:|
| 0 | Manji ili jednak 29,6% | 14.300 | 52,6% |
| 1 | Veći od 29,6% | 12.910 | 47,4% |

Sedam ulaznih atributa ima nedostajuće vrednosti. Najviše ih je u `PAPTEST` (2.202, oko 8,1% oblasti). Slede `COREW` (109), `COREM` (103), `TEETHLOST` (60), `MAMMOUSE` (37), `COLON_SCREEN` (19) i `ACCESS2` (1). Za svaki od tih šest atributa nedostaje manje od 0,5% vrednosti.

## 3. Podela podataka i način ocenjivanja

Model dobija 23 zdravstvena pokazatelja. Iz ulaza su isključeni `OBESITY`, ciljna klasa, identifikator oblasti, država, grad i broj stanovnika. Direktno uključivanje `OBESITY` otkrilo bi odgovor jer je klasa određena upravo njegovim poređenjem sa pragom.

Grad je određen kombinacijom savezne države i naziva grada. Podela pomoću `GroupShuffleSplit` izdvaja 20% gradova za test. Pošto gradovi imaju različit broj oblasti, udeo test redova iznosi oko 17,5%.

| Skup | Gradovi | Oblasti | Udeo klase 1 |
|---|---:|---:|---:|
| Trening | 400 | 22.436 | 47,21% |
| Test | 100 | 4.774 | 48,58% |

Nijedan grad se ne pojavljuje u oba skupa. Na trening skupu sprovedeno je pet krugova validacije pomoću `StratifiedGroupKFold`. Sve oblasti istog grada zajedno ulaze u validaciju tačno jednom. Po krugu je izdvojeno između 4.470 i 4.506 oblasti, sa udelom klase 1 od 46,98% do 47,36%. Za podele je korišćeno `random_state=42`.

- **ROC-AUC** meri koliko uspešno model rangira oblasti iznad praga ispred oblasti na pragu ili ispod njega.
- **F1 za klasu 1** je harmonijska sredina preciznosti i odziva. Opada i kada model pogrešno označi oblast kao pozitivnu i kada propusti pozitivnu oblast.
- **Tačnost** je udeo svih ispravno klasifikovanih oblasti.

Validacioni proseci daju jednaku težinu svakom krugu. Sve transformacije koje uče parametre iz podataka prilagođene su samo trening delu odgovarajućeg kruga.

## 4. Povezanost zdravstvenih pokazatelja

Na trening skupu analizirane su Pearsonova linearna korelacija i Spearmanova korelacija rangova sa kontinuiranom vrednošću `OBESITY`. Među najizraženijim vezama su sledeće.

| Pokazatelj | Pearson | Spearman |
|---|---:|---:|
| Pušenje (`CSMOKING`) | 0,836 | 0,838 |
| Gubitak zuba (`TEETHLOST`) | 0,832 | 0,821 |
| Loše fizičko zdravlje (`PHLTH`) | 0,818 | 0,801 |
| Fizička neaktivnost (`LPA`) | 0,805 | 0,800 |
| Loše mentalno zdravlje (`MHLTH`) | 0,765 | 0,772 |
| Poseta stomatologu (`DENTAL`) | −0,778 | −0,770 |

U prvom pregledu izdvojeno je 12 atributa čija je apsolutna Spearmanova korelacija sa gojaznošću najmanje 0,65. Među njima je pronađeno 13 parova sa apsolutnom međusobnom korelacijom od najmanje 0,90. Proširenjem analize na svih 23 ulaza pronađeno je **15 jedinstvenih parova** od 253 moguća.

Najjače su povezani `KIDNEY` i `STROKE` (ρ = 0,974), zatim `DIABETES` i `KIDNEY` (ρ = 0,950). Visoka povezanost ukazuje na moguće preklapanje informacija. Korisnost ovih atributa dodatno je proverena ponovnim treniranjem modela nakon njihovog izostavljanja.

## 5. Poređenje klasifikatora

U osnovnom poređenju sva četiri klasifikatora koriste 23 atributa i imputaciju medijanom. Za logističku regresiju ulazi su dodatno standardizovani. Dummy uvek predviđa najčešću klasu, Random Forest kombinuje glasove stabala, a HistGradientBoosting uzastopno dodaje stabla koja ispravljaju prethodne greške.

| Model | ROC-AUC prosek | Standardna devijacija | F1 prosek | Standardna devijacija |
|---|---:|---:|---:|---:|
| HistGradientBoosting | 0,9639 | 0,0219 | 0,8914 | 0,0362 |
| Random Forest | 0,9599 | 0,0251 | 0,8840 | 0,0419 |
| Logistička regresija | 0,9547 | 0,0261 | 0,8742 | 0,0362 |
| Dummy | 0,5000 | 0,0000 | 0,0000 | 0,0000 |

Dummy uvek bira klasu 0, pa ne prepoznaje nijednu oblast klase 1. HistGradientBoosting ima najviše prosečne ocene i izabran je za detaljnije eksperimente. U odnosu na Random Forest, razlika proseka iznosi 0,0040 za ROC-AUC i 0,0074 za F1. Standardne devijacije opisuju variranje ocena među podelama gradova.

## 6. Dodatni eksperimenti na trening gradovima

### 6.1. Obrada nedostajućih vrednosti

HistGradientBoosting može direktno da obrađuje `NaN`. Ta mogućnost upoređena je sa popunjavanjem medijanom i sa dodavanjem binarnih indikatora koji beleže gde je vrednost nedostajala.

| Obrada | Prosečni ROC-AUC | Prosečni F1 |
|---|---:|---:|
| Medijana | 0,963855 | 0,891408 |
| Originalni NaN | 0,963856 | 0,891889 |
| Medijana i indikatori | 0,963543 | 0,890474 |

Raspon proseka je oko 0,00031 za ROC-AUC i 0,00142 za F1. Na ovim podelama dodavanje indikatora nije poboljšalo prosečne ocene.

### 6.2. Izbor deset atributa

U svakom krugu atributi su rangirani prema apsolutnoj Spearmanovoj korelaciji sa kontinuiranom vrednošću `OBESITY` samo na delu za učenje. Tako validacione oblasti nisu uticale na izbor. Obe varijante koriste originalne praznine.

| Krug | ROC-AUC, 23 | ROC-AUC, 10 | F1, 23 | F1, 10 |
|---|---:|---:|---:|---:|
| 1 | 0,9260 | 0,8707 | 0,8386 | 0,7798 |
| 2 | 0,9808 | 0,9590 | 0,9184 | 0,8796 |
| 3 | 0,9793 | 0,9608 | 0,9136 | 0,8758 |
| 4 | 0,9629 | 0,9426 | 0,8923 | 0,8458 |
| 5 | 0,9702 | 0,9582 | 0,8966 | 0,8823 |
| **Prosek** | **0,9639** | **0,9382** | **0,8919** | **0,8526** |

Model sa 23 atributa ostvario je više ocene u svih pet krugova. Najveći pad pri izboru deset atributa zabeležen je u prvom krugu, u kojem su obe varijante imale najniže rezultate.

### 6.3. Permutaciona važnost

Na validacionom delu svakog kruga vrednosti jednog atributa nasumično su izmešane tri puta. Za model sa 23 atributa izmeren je prosečan pad ROC-AUC u odnosu na rezultat pre mešanja. Veći pad znači da se model više oslanjao na taj atribut.

| Atribut | Prosečan pad ROC-AUC | Broj izbora među prvih 10 |
|---|---:|---:|
| CSMOKING | 0,081884 | 5/5 |
| LPA | 0,034032 | 5/5 |
| ACCESS2 | 0,031436 | 0/5 |
| DIABETES | 0,027059 | 5/5 |
| PAPTEST | 0,021766 | 0/5 |

**ACCESS2 i PAPTEST nijednom nisu izabrani među prvih deset**, a nalaze se među pet najvažnijih atributa po padu ROC-AUC. Posebno je zanimljiv PAPTEST, čija je Spearmanova korelacija sa gojaznošću zaokružena na tri decimale 0,000. Pojedinačna korelacija može propustiti informacije korisne u kombinaciji sa drugim pokazateljima. Kod jako povezanih atributa pojedinačna permutaciona važnost može biti mala jer drugi atribut prenosi sličnu informaciju.

### 6.4. Izostavljanje KIDNEY i STROKE

Za svaku varijantu model je ponovo treniran u svakom krugu sa originalnim prazninama. Promene su izračunate u odnosu na model sa 23 atributa, pre zaokruživanja.

| Varijanta | ROC-AUC | F1 | Promena ROC-AUC | Promena F1 |
|---|---:|---:|---:|---:|
| Svih 23 | 0,963856 | 0,891889 | — | — |
| Bez KIDNEY | 0,963930 | 0,893309 | +0,000074 | +0,001420 |
| Bez STROKE | 0,964037 | 0,891518 | +0,000181 | −0,000372 |
| Bez oba | 0,963960 | 0,892407 | +0,000104 | +0,000517 |

Izostavljanje oba atributa menja prosečni ROC-AUC za oko 0,0001 i F1 za oko 0,0005. Ako bi prikupljanje ovih pokazatelja predstavljalo trošak, rezultati opravdavaju dodatnu proveru modela sa 21 atributom.

### 6.5. KNN imputacija

U dodatnom eksperimentu praznine su popunjene na osnovu pet najbližih suseda. Atributi su standardizovani pre računanja rastojanja i vraćeni na izvornu skalu nakon imputacije. Skaler i KNN prilagođeni su samo delu za učenje u svakom od istih pet krugova.

| Model | ROC-AUC medijana | ROC-AUC KNN | F1 medijana | F1 KNN |
|---|---:|---:|---:|---:|
| Dummy | 0,5000 | 0,5000 | 0,0000 | 0,0000 |
| Logistička regresija | 0,9547 | 0,9537 | 0,8742 | 0,8731 |
| Random Forest | 0,9599 | 0,9595 | 0,8840 | 0,8840 |
| HistGradientBoosting | 0,9639 | 0,9631 | 0,8914 | 0,8908 |

KNN ni kod jednog modela nije povećao prosečne ocene u odnosu na medijanu. Najveći pad iznosio je oko 0,0011 za F1 logističke regresije.

## 7. Završna evaluacija na 100 izdvojenih gradova

Random Forest je ocenjen prvi, a HistGradientBoosting je naknadno ocenjen na istom test skupu na osnovu rezultata grupne validacije. Oba modela su trenirana na svih 400 trening gradova sa **23 atributa i imputacijom medijanom**. Varijante sa originalnim prazninama, KNN imputacijom ili smanjenim brojem atributa ocenjene su samo u validaciji.

| Model | Tačno od 4.774 | Tačnost | ROC-AUC | F1 za klasu 1 |
|---|---:|---:|---:|---:|
| Random Forest | 4.235 | 88,71% | 0,9560 | 0,8828 |
| HistGradientBoosting | 4.236 | 88,73% | 0,9573 | 0,8824 |

### Raspodela grešaka

| Model | Tačno prepoznata klasa 0 | Lažno pozitivne | Lažno negativne | Tačno prepoznata klasa 1 |
|---|---:|---:|---:|---:|
| Random Forest | 2.205 | 250 | 289 | 2.030 |
| HistGradientBoosting | 2.217 | 238 | 300 | 2.019 |

HistGradientBoosting je pogrešno označio 12 oblasti manje kao iznadprosečne, ali je propustio 11 oblasti više koje su zaista bile iznad praga. Otuda razlika od samo jedne tačno klasifikovane oblasti. Ako je prioritet da se propusti što manje oblasti iznad praga, Random Forest je pri korišćenom pravilu klasifikacije imao blagu prednost u odzivu.

## 8. Zaključak i ograničenja

Za dalji rad opravdano je zadržati **HistGradientBoosting sa svih 23 atributa**. Medijana je jednostavan izbor sa potvrđenim rezultatom na izdvojenim gradovima. Direktna obrada praznina dala je gotovo iste validacione ocene. Najjasniji nalaz je da izbor samo na osnovu pojedinačne korelacije sa gojaznošću smanjuje uspešnost modela u svih pet krugova.

Rezultate treba tumačiti u okviru analiziranih podataka.

- Jedinica analize je oblast. Iz rezultata se ne može zaključiti koliki je rizik pojedinačne osobe niti da određeni pokazatelj uzrokuje gojaznost.
- Svi pokazatelji odnose se na istu godinu. Grupna podela proverava primenu na drugim gradovima, dok bi za prognozu budućih godina bili potrebni podaci iz više perioda.
- Oba završna modela ocenjena su na istih 100 gradova. Razlike su opisne, a statistička značajnost nije ispitivana.

## 9. Reprodukcija analize

Notebook učitava `500_cities_dataset.parquet` iz svog direktorijuma. Za pokretanje su potrebni Python, Jupyter, pandas, pyarrow, matplotlib, seaborn i scikit-learn. Ćelije se izvršavaju redom.

| Generisani fajl | Sadržaj |
|---|---|
| `rezultat_dataset_v1.csv` | Preoblikovani pokazatelji za sve geografske nivoe |
| `rezultat_dataset_v2.csv` | Oblasti sa poznatim udelom gojaznih odraslih |
| `rezultat_dataset_v3.csv` | Iste oblasti sa dodatom klasom `OBESITY_HIGH` |
| `train_dataset.csv` i `test_dataset.csv` | Podela po gradovima za modeliranje i završnu proveru |

U [notebooku](prvi_projekat.ipynb) se nalaze i grafikoni raspodele, korelacione matrice, svih 15 jako povezanih parova, izbor deset atributa po krugu i permutacione važnosti za sva 23 ulaza.
