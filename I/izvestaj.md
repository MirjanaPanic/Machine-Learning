# Predviđanje iznadprosečne gojaznosti odraslih u gradskim oblastima SAD

Izveštaj uz [prvi_projekat.ipynb](prvi_projekat.ipynb) · Podaci za 2016. godinu

## Sažetak

Na osnovu 23 zdravstvena pokazatelja procenjuje se da li udeo gojaznih odraslih u oblasti prelazi nacionalnu procenu od 29,6%. Konačan model je **HistGradientBoosting sa podešenim hiperparametrima i svih 23 atributa**. U validaciji na 400 trening gradova imao je najviši prosečni ROC-AUC (0,967777) i F1 0,896528. Stacking sa podešenim osnovnim modelima bio je blizu, sa ROC-AUC 0,965794. Među pojedinačnim modelima najbolje je rangirana logistička regresija (0,957061).

Na 100 izdvojenih gradova konačan model postiže **ROC-AUC 0,9642** (95% interval 0,9491–0,9791), **F1 0,8935** i tačnost 89,67%.

Izbor manjeg broja atributa nije doneo potvrđeno poboljšanje. Deset atributa izabranih prema pojedinačnoj korelaciji smanjilo je prosečni ROC-AUC za 0,0256. Prividna prednost skupa od 17 atributa nije potvrđena kada je izbor ponovljen unutar svakog kruga validacije.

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

## 2. Ciljna promenljiva i kvalitet trening podataka

Nacionalna procena iz reda za SAD određuje ciljnu promenljivu `OBESITY_HIGH`. Klasa 1 označava oblasti u kojima je udeo gojaznih odraslih strogo veći od 29,6%. Ostale oblasti pripadaju klasi 0. Sve statistike u ovom odeljku računaju se nakon podele opisane u odeljku 3, samo na trening skupu.

| Klasa | Broj oblasti | Udeo |
|---|---:|---:|
| 0 | 11.845 | 52,79% |
| 1 | 10.591 | 47,21% |

Među 22.436 trening oblasti nema ponovljenih identifikatora. Prosečna gojaznost je 30,02%, medijana 29,0%, a raspon od 9,1% do 57,5%. Srednjih 50% vrednosti nalazi se između 23,9% i 35,1%. Prema pravilu 1,5 interkvartilnog raspona granice su 7,1% i 51,9%. Ispod donje granice nema oblasti, a iznad gornje ih je 126. Zadržane su jer visoka stopa sama po sebi ne ukazuje na grešku i te oblasti su posebno važne za postavljeni problem.

Najviše praznina ima `PAPTEST` (1.335 ili 5,95%). Slede `COREW` (88), `COREM` (86), `TEETHLOST` (49), `MAMMOUSE` (28), `COLON_SCREEN` (15) i `ACCESS2` (1). Za svaki od tih šest atributa nedostaje manje od 0,4% vrednosti. Medijana je zato izabrana kao jednostavan početni postupak, a alternative su proverene u odeljku 6.

## 3. Podela podataka i način ocenjivanja

Model dobija 23 zdravstvena pokazatelja. Iz ulaza su isključeni `OBESITY`, ciljna klasa, identifikator oblasti, država, grad i broj stanovnika. Direktno uključivanje `OBESITY` otkrilo bi odgovor jer je klasa određena upravo njegovim poređenjem sa pragom.

Grad je određen kombinacijom savezne države i naziva grada. Podela pomoću `GroupShuffleSplit` izdvaja 20% gradova za test. Pošto gradovi imaju različit broj oblasti, udeo test redova iznosi oko 17,5%.

| Skup | Gradovi | Oblasti | Udeo klase 1 |
|---|---:|---:|---:|
| Trening | 400 | 22.436 | 47,21% |
| Test | 100 | 4.774 | 48,58% |

Nijedan grad se ne pojavljuje u oba skupa. Na trening skupu sprovedeno je pet krugova validacije pomoću `StratifiedGroupKFold`. Sve oblasti istog grada zajedno ulaze u validaciju tačno jednom. Po krugu je izdvojeno između 4.470 i 4.506 oblasti, sa udelom klase 1 od 46,98% do 47,36%. Za podele je korišćeno `random_state=42`.

- **Glavna metrika je prosečni ROC-AUC.** Ako se oblasti rangiraju radi određivanja prioriteta za dodatnu analizu, poželjno je da oblast iznad nacionalnog praga dobije viši skor od oblasti na pragu ili ispod njega. ROC-AUC meri uspešnost tog rangiranja bez unapred izabranog praga klasifikatora.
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

### 5.1. Početne konfiguracije

Svih sedam klasifikatora koristi 23 atributa i imputaciju medijanom. Logistička regresija, linearni SVM i KNN koriste i standardizaciju. Svaki postupak pripreme deo je odgovarajućeg Pipeline-a. Tabela prikazuje proseke i standardne devijacije (SD) kroz pet krugova.

| Model | ROC-AUC | SD ROC-AUC | F1 | SD F1 |
|---|---:|---:|---:|---:|
| HistGradientBoosting | 0,96385 | 0,02188 | 0,89141 | 0,03616 |
| Random Forest | 0,95989 | 0,02513 | 0,88400 | 0,04193 |
| Logistička regresija | 0,95471 | 0,02612 | 0,87423 | 0,03620 |
| Linearni SVM | 0,95426 | 0,02660 | 0,87421 | 0,03778 |
| KNN klasifikator | 0,93247 | 0,03531 | 0,87340 | 0,04231 |
| Stablo odlučivanja | 0,83612 | 0,03938 | 0,83036 | 0,03542 |
| Dummy | 0,50000 | 0,00000 | 0,00000 | 0,00000 |

Dummy uvek predviđa većinsku klasu 0 i propušta sve pozitivne oblasti. Među pojedinačnim modelima izdvojeni su **logistička regresija i linearni SVM** jer imaju dva najviša prosečna ROC-AUC. Oba uče linearnu granicu. Logistička regresija daje procenu verovatnoće, dok SVM rangira oblasti prema položaju u odnosu na granicu odlučivanja.

### 5.2. Podešavanje hiperparametara

GridSearchCV je ispitao 118 kombinacija za šest modela, uključujući početna podešavanja. Izbor je zasnovan na prosečnom ROC-AUC na istih pet podela. F1 se odnosi na konfiguraciju izabranu po ROC-AUC.

| Model | Izabrano podešavanje | ROC-AUC pre | ROC-AUC posle | F1 pre | F1 posle |
|---|---|---:|---:|---:|---:|
| HistGradientBoosting | Stopa učenja 0,1, 300 iteracija, do 63 lista, L2 = 10 | 0,963855 | 0,967777 | 0,891408 | 0,896528 |
| Random Forest | 300 stabala, `max_features="sqrt"`, najmanje 1 primer u listu | 0,959888 | 0,960616 | 0,883996 | 0,884922 |
| Logistička regresija | C = 0,03, uravnotežene težine klasa | 0,954710 | 0,957061 | 0,874229 | 0,877386 |
| Linearni SVM | C = 0,003, uravnotežene težine klasa | 0,954264 | 0,957042 | 0,874213 | 0,877333 |
| KNN klasifikator | 50 suseda, Menhetn rastojanje, ponderisanje po rastojanju | 0,932466 | 0,954711 | 0,873402 | 0,878071 |
| Stablo odlučivanja | Gini, dubina do 10, najmanje 60 primera u listu | 0,836121 | 0,936789 | 0,830359 | 0,854555 |

Najviše su napredovali stablo odlučivanja (+0,10067 ROC-AUC) i KNN (+0,02224). Logistička regresija i linearni SVM ostali su vodeći pojedinačni modeli po glavnoj metrici, dok je KNN među njima ostvario najviši F1. HistGradientBoosting je zadržao prvo mesto i napredovao za 0,00392. Korišćenje istih podela za izbor i prikaz rezultata može dati optimističnu procenu uspešnosti.

### 5.3. Stacking

Stacking kombinuje procene logističke regresije i HistGradientBoostinga. Prva modeluje linearnu vezu sa logaritmom odnosa šansi, a drugi može da prepozna nelinearne veze i interakcije. Kao metamodel izabrana je regularizovana logistička regresija jer kombinuje samo dve verovatnoće.

U svakom od pet spoljnih krugova gradovi iz dela za učenje podeljeni su na tri unutrašnje grupe. Za svaku oblast oba osnovna modela dala su po jednu predikciju bez učenja na njenom gradu. Metamodel je učio na tim predikcijama (*out-of-fold*). Za spoljnu validaciju osnovni modeli su ponovo obučeni na celom trening delu kruga. Korišćeni su njihovi najbolji hiperparametri iz odeljka 5.2. Oni su izabrani na istim spoljnim podelama, pa ocena stackinga, kao i ocene podešenih pojedinačnih modela, može biti blago optimistična.

| C metamodela | Prosečni ROC-AUC | Prosečni F1 |
|---:|---:|---:|
| 0,1 | 0,965794 | 0,896394 |
| 1 | 0,965576 | 0,895895 |
| 10 | 0,965546 | 0,895849 |

Sa početnim konfiguracijama osnovnih modela najbolji stacking je imao ROC-AUC 0,964231 i F1 0,890197, pa je podešavanje popravilo obe ocene. Ipak, podešeni HistGradientBoosting samostalno ima za 0,00198 viši ROC-AUC, uz gotovo isti F1. Stacking je po ROC-AUC bio bolji u dva od pet krugova. Zato je izabran jednostavniji model. Statistička značajnost razlike nije ispitana.

## 6. Dodatni eksperimenti na trening gradovima

Ako nije drugačije navedeno, eksperimenti u ovom odeljku koriste početne konfiguracije modela.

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

### 6.2.1. Uzajamna informacija (Mutual Information)

Uzajamna informacija (MI) meri koliko poznavanje vrednosti jednog atributa smanjuje neizvesnost o klasi. Može da otkrije i nemonotone veze. Veća vrednost znači jaču zavisnost, bez informacije o smeru. Ocene su izražene u natima i nisu ograničene na interval od 0 do 1.

U svakom od pet krugova Pipeline bira 10 od 23 atributa na delu za učenje. Za MI koristimo `SelectKBest` i `mutual_info_classif` sa tri suseda i binarnom klasom `OBESITY_HIGH`. Samo za računanje MI popunjavamo praznine medijanama iz dela za učenje. Spearmanov postupak koristi apsolutnu korelaciju sa kontinuiranim `OBESITY` na dostupnim parovima. Ova kolona se prosleđuje samo selektoru. Zbog različitih ciljnih promenljivih i obrade praznina razliku u rezultatima ne možemo pripisati samo meri povezanosti.

U sve tri varijante HistGradientBoosting dobija originalne vrednosti sa NaN. Proseci MI služe za opis atributa nakon validacije. Svaki krug ima svoj izbor.

| Ulazi | Prosečni ROC-AUC | Prosečni F1 |
|---|---:|---:|
| Svih 23 | 0,963856 | 0,891889 |
| Spearman, 10 | 0,938238 | 0,852646 |
| MI, 10 | 0,938915 | 0,854933 |

Najviše prosečne MI ocene imaju CSMOKING (0,3268), TEETHLOST (0,3152) i LPA (0,3084). Devet atributa je izabrano u svih pet krugova. Deseto mesto zauzima KIDNEY tri puta, a CASTHMA i ACCESS2 po jednom.

Obe metode biraju isti skup u četiri kruga. U trećem MI uključuje ACCESS2 umesto KIDNEY. Samo u tom krugu se ocene razlikuju. U proseku MI daje za oko 0,00068 viši ROC-AUC i za 0,00229 viši F1 od Spearmanovog izbora. Statistička značajnost ove razlike nije ispitana.

**Zadržavamo 23 atributa za dalje poređenje.** Deset izvornih pokazatelja lakše je pojedinačno pregledati, ali oba postupka smanjuju obe ocene u svih pet krugova. Čak i uz MI prosečni ROC-AUC opada za oko 0,02494, a F1 za 0,03696 u odnosu na svih 23 atributa.

### 6.2.2. RFECV i ponovljeno podešavanje na manjim skupovima

RFECV polazi od svih 23 atributa i postupno izbacuje onaj sa najmanjim apsolutnim koeficijentom logističke regresije. Na celom trening skupu izabrao je 17 atributa. Izostavljeni su `MAMMOUSE`, `TEETHLOST`, `MHLTH`, `CASTHMA`, `BINGE` i `COREW`. Ispitan je i skup od 18 atributa, bez `CANCER`, `MAMMOUSE`, `PAPTEST`, `CHECKUP` i `KIDNEY`. Za oba skupa ponovljena je cela pretraga iz odeljka 5.2.

| Model | ROC-AUC, 23 | ROC-AUC, 18 | ROC-AUC, 17 | F1, 23 | F1, 18 | F1, 17 |
|---|---:|---:|---:|---:|---:|---:|
| HistGradientBoosting | 0,9678 | 0,9577 | 0,9702 | 0,8965 | 0,8812 | 0,9022 |
| Random Forest | 0,9606 | 0,9530 | 0,9630 | 0,8849 | 0,8786 | 0,8885 |
| Logistička regresija | 0,9571 | 0,9495 | 0,9615 | 0,8774 | 0,8662 | 0,8820 |
| Linearni SVM | 0,9570 | 0,9496 | 0,9614 | 0,8773 | 0,8662 | 0,8831 |
| KNN klasifikator | 0,9547 | 0,9499 | 0,9600 | 0,8781 | 0,8720 | 0,8846 |
| Stablo odlučivanja | 0,9368 | 0,9272 | 0,9370 | 0,8546 | 0,8407 | 0,8589 |

Skup od 18 atributa lošiji je kod svih modela. Skup od 17 deluje bolje, ali su na njegov izbor uticali i validacioni gradovi. Zato je RFECV ponovljen u svakom krugu samo na gradovima za učenje, sa unutrašnjom podelom po gradovima. U ovoj proveri svi skupovi koriste iste parametre, podešene na 23 atributa.

| Podešeni model | ROC-AUC, svih 23 | ROC-AUC, RFECV u krugu | ROC-AUC, fiksnih 17 | RFECV u krugu bolji od 23 |
|---|---:|---:|---:|---:|
| HistGradientBoosting | 0,9678 | 0,9670 | 0,9696 | 1/5 |
| Random Forest | 0,9606 | 0,9600 | 0,9629 | 2/5 |
| Logistička regresija | 0,9571 | 0,9558 | 0,9609 | 1/5 |
| Linearni SVM | 0,9570 | 0,9559 | 0,9611 | 1/5 |
| KNN klasifikator | 0,9547 | 0,9560 | 0,9594 | 3/5 |
| Stablo odlučivanja | 0,9368 | 0,9355 | 0,9368 | 4/5 |

Prednost manjeg skupa se gubi kod pet od šest modela. Po krugovima je izabrano 15, 20, 18, 12 i 17 atributa, pa ni njihov broj nije stabilan. Dvanaest atributa izabrano je u svih pet krugova, a `MAMMOUSE`, `TEETHLOST` i `COREW` nijednom. **Za konačan model zadržana su sva 23 atributa.**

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

U dodatnom eksperimentu sa četiri prvobitna modela praznine su popunjene na osnovu pet najbližih suseda. Atributi su standardizovani pre računanja rastojanja i vraćeni na izvornu skalu nakon imputacije. Skaler i KNN prilagođeni su samo delu za učenje u svakom od istih pet krugova.

| Model | ROC-AUC medijana | ROC-AUC KNN | F1 medijana | F1 KNN |
|---|---:|---:|---:|---:|
| Dummy | 0,5000 | 0,5000 | 0,0000 | 0,0000 |
| Logistička regresija | 0,9547 | 0,9537 | 0,8742 | 0,8731 |
| Random Forest | 0,9599 | 0,9595 | 0,8840 | 0,8840 |
| HistGradientBoosting | 0,9639 | 0,9631 | 0,8914 | 0,8908 |

KNN ni kod jednog modela nije povećao prosečne ocene u odnosu na medijanu. Najveći pad iznosio je oko 0,0011 za F1 logističke regresije.

## 7. Evaluacija na 100 izdvojenih gradova

### 7.1. Ranija evaluacija početnih konfiguracija

Random Forest i HistGradientBoosting ocenjeni su na istih 100 gradova pre proširenja poređenja. Oba su obučena na 400 trening gradova sa 23 atributa i imputacijom medijanom. Ovi rezultati odnose se na početne konfiguracije. Test skup je već pregledan u ovoj fazi i nije ponovo korišćen pri podešavanju modela ili ocenjivanju stackinga.

| Model | Tačno od 4.774 | Tačnost | ROC-AUC | F1 za klasu 1 |
|---|---:|---:|---:|---:|
| Random Forest | 4.235 | 88,71% | 0,9560 | 0,8828 |
| HistGradientBoosting | 4.236 | 88,73% | 0,9573 | 0,8824 |

#### Raspodela grešaka

| Model | Tačno prepoznata klasa 0 | Lažno pozitivne | Lažno negativne | Tačno prepoznata klasa 1 |
|---|---:|---:|---:|---:|
| Random Forest | 2.205 | 250 | 289 | 2.030 |
| HistGradientBoosting | 2.217 | 238 | 300 | 2.019 |

HistGradientBoosting je pogrešno označio 12 oblasti manje kao iznadprosečne, ali je propustio 11 oblasti više koje su zaista bile iznad praga. Otuda razlika od samo jedne tačno klasifikovane oblasti. Ako je prioritet da se propusti što manje oblasti iznad praga, Random Forest je pri korišćenom pravilu klasifikacije imao blagu prednost u odzivu.

### 7.2. Završna evaluacija konačnog modela

Podešeni HistGradientBoosting sa 23 atributa izabran je na osnovu validacije, obučen na svih 400 trening gradova i jednom ocenjen na test gradovima. Interval poverenja dobijen je ponovnim uzorkovanjem celih gradova (2.000 uzoraka), jer oblasti istog grada nisu nezavisne.

| Metrika | Vrednost | 95% interval |
|---|---:|---:|
| ROC-AUC | 0,9642 | 0,9491–0,9791 |
| F1 za klasu 1 | 0,8935 | 0,8615–0,9196 |
| Tačnost | 89,67% | — |
| Preciznost za klasu 1 | 0,8952 | — |
| Odziv za klasu 1 | 0,8918 | — |

Model je ispravno klasifikovao 4.281 od 4.774 oblasti: 2.213 iz klase 0 i 2.068 iz klase 1. Lažno pozitivnih je 242, a lažno negativnih 251. ROC-AUC je blizak validacionom proseku od 0,9678. U odnosu na početnu konfiguraciju istog modela, ROC-AUC je viši za oko 0,007, a ispravno je klasifikovano 45 oblasti više.

## 8. Zaključak i ograničenja

Konačan izbor je HistGradientBoosting sa podešenim hiperparametrima i svih 23 atributa. Imao je najviši validacioni ROC-AUC, a jednostavniji je od stackinga. Na izdvojenim gradovima zadržao je sličnu uspešnost. Logistička regresija je najbolji pojedinačni model i može poslužiti kada je važnije lakše tumačenje.

Manji skupovi atributa nisu doneli potvrđeno poboljšanje. Poređenje običnog i ugnježdenog RFECV pokazuje zašto izbor atributa treba da bude deo validacije, a ne korak pre nje.

Rezultate treba tumačiti u okviru analiziranih podataka.

- Jedinica analize je oblast. Iz rezultata se ne može zaključiti koliki je rizik pojedinačne osobe niti da određeni pokazatelj uzrokuje gojaznost.
- Svi pokazatelji odnose se na istu godinu. Grupna podela proverava primenu na drugim gradovima, dok bi za prognozu budućih godina bili potrebni podaci iz više perioda.
- Istih 100 test gradova korišćeno je ranije za ocenu početnih konfiguracija, pa skup nije bio potpuno netaknut pri završnoj evaluaciji. Razlike između modela su opisne, a statistička značajnost nije ispitivana.
- Hiperparametri su izabrani na istim podelama na kojima su prikazane validacione ocene, pa one mogu biti blago optimistične.

## 9. Reprodukcija analize

Notebook učitava `500_cities_dataset.parquet` iz svog direktorijuma. Za pokretanje su potrebni Python, Jupyter, NumPy, pandas, pyarrow, matplotlib, seaborn i scikit-learn. Ćelije se izvršavaju redom.

| Generisani fajl | Sadržaj |
|---|---|
| `rezultat_dataset_v1.csv` | Preoblikovani pokazatelji za sve geografske nivoe |
| `rezultat_dataset_v2.csv` | Oblasti sa poznatim udelom gojaznih odraslih |
| `rezultat_dataset_v3.csv` | Iste oblasti sa dodatom klasom `OBESITY_HIGH` |
| `train_dataset.csv` i `test_dataset.csv` | Podela po gradovima za modeliranje i završnu proveru |

U [notebooku](prvi_projekat.ipynb) se nalaze i grafikoni raspodele, korelacione matrice, svih 15 jako povezanih parova, izbor atributa po krugu i permutacione važnosti za sva 23 ulaza.
