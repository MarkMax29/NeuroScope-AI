# 🧠 NeuroScope AI

### Sistem inteligent pentru analiza longitudinală, vizualizarea și estimarea evoluției volumetrice a tumorilor cerebrale din imagini RMN

## Descriere pe scurt

**NeuroScope AI** este o aplicație software destinată cercetării și demonstrării posibilității de a **compara investigații RMN cerebrale ale aceluiași pacient, efectuate în momente diferite**. Aplicația va integra vizualizarea imaginilor, alinierea spațială, segmentarea tumorilor, calcularea volumelor, identificarea modificărilor și prezentarea evoluției în timp.

Ca extensie experimentală, ne propunem să investigăm dacă istoricul mai multor examinări poate fi folosit pentru **estimarea volumului tumoral la un moment viitor**. Predicția va fi însoțită de evaluarea erorilor și, dacă datele permit, de intervale de incertitudine; nu va fi prezentată drept pronostic clinic.

Este un prototip academic, evaluat pe date publice anonimizate.

---

## 1. Problema abordată și motivația

### 1.1 Ce problemă rezolvă?

Examinările RMN repetate sunt relevante în monitorizarea tumorilor cerebrale, însă compararea lor poate fi dificilă din cauza diferențelor de poziționare, rezoluție, protocol de achiziție, preprocesare și segmentare. Compararea simplă a două volume poate induce concluzii greșite dacă imaginile nu sunt compatibile sau măștile tumorale sunt imprecise.

**Problema abordată:** cum putem realiza un flux software reproductibil care să compare imagini RMN succesive și să **cuantifice modificările regiunilor tumorale**, indicând în același timp limitele măsurătorilor?

### 1.2 Obiective

- Importul și organizarea examinării inițiale (**T0**) și a celor ulterioare (**T1, T2, …**).
- Verificarea metadatelor și alinierea spațială a imaginilor.
- Utilizarea segmentărilor de referință și integrarea unui model AI de segmentare.
- Calcularea volumelor tumorale și a diferențelor absolute și procentuale.
- Compararea vizuală a examinărilor în 2D, cu o extensie 3D.
- Evaluarea fiabilității măsurătorilor și a sensibilității la erori de segmentare/aliniere.
- Investigarea **predicției volumului la următorul moment de examinare**, dacă datele și rezultatele justifică această extensie.

### 1.3 Ce nu pretindem că face aplicația

NeuroScope AI nu identifică automat tipul histologic al unei tumori, nu stabilește singură progresia clinică sau pseudoprogresia, nu recomandă tratamente și nu garantează evoluția viitoare. O creștere a volumului unei regiuni segmentate nu este echivalentă, de una singură, cu un diagnostic de progresie tumorală.

---

## 2. Documentare: proiecte existente, articole și dataseturi

### 2.1 Proiecte și tehnologii existente

| Soluție / proiect | Ce oferă | Relația cu NeuroScope AI |
|---|---|---|
| [3D Slicer](https://www.slicer.org/) | Vizualizare și analiză de imagini medicale 2D/3D, extensii pentru segmentare | Reper pentru funcțiile de explorare și măsurare; nu vom pretinde că inventăm vizualizarea RMN |
| [nnU-Net](https://doi.org/10.1038/s41592-020-01008-z) | Configurare automată a fluxurilor de segmentare biomedicală | Candidat pentru un model de segmentare de referință |
| [MONAI](https://monai.io/) | Biblioteci și fluxuri deep learning pentru imagistică medicală | Infrastructură pentru inferență, preprocesare și evaluare |
| [MONAI Label](https://github.com/Project-MONAI/MONAILabel) | Adnotare medicală asistată de AI | Exemplu de funcționalitate existentă, relevantă pentru analiza diferențiatorilor |
| [DeepBraTumIA / HD-GLIO-AUTO](https://doi.org/10.1038/s41597-022-01881-7) | Segmentări automate disponibile în LUMIERE | Posibile puncte de comparație și surse de măști, dar nu adevăr de referință expert |

### 2.2 Dataseturi longitudinale candidate

**Dataset longitudinal** înseamnă că avem examinări ale **aceluiași pacient** la mai multe momente, nu doar imagini provenite de la pacienți diferiți.

| Dataset | Conținut longitudinal | Segmentări / adnotări | Utilizare propusă |
|---|---|---|---|
| **[UCSF-ALPTDG](https://imagingdatasets.ucsf.edu/dataset/2)** | 298 pacienți, câte **2** examinări post-tratament (596 examinări) | Segmentări voxel-cu-voxel realizate de experți, inclusiv subregiuni tumorale | **Dataset principal pentru MVP**: comparație T0–T1 și evaluarea volumelor |
| **[LUMIERE](https://doi.org/10.1038/s41597-022-01881-7)** | 91 pacienți cu glioblastom, **638 momente de examinare** și 2487 imagini RMN | Segmentări **automate**, plus evaluări RANO de experți pentru anumite examinări | Evoluție la mai multe momente, grafice și cercetare exploratorie pentru predicție |
| **[BraTS Longitudinal](https://www.synapse.org/Synapse:syn28740011)** | Benchmark descris în literatura din 2026 cu **164 pacienți și 612 examinări**, aproximativ 3–5 momente/pacient | De verificat exact versiunea, disponibilitatea măștilor și drepturile de acces | Validare suplimentară / experimente longitudinale, dacă accesul este posibil |
| **[Burdenko-GBM-Progression](https://www.cancerimagingarchive.net/collection/burdenko-gbm-progression/)** | 180 pacienți; examinare inițială și un număr variabil de follow-up-uri | RMN, informații de tratament și alte date; disponibilitatea măștilor potrivite trebuie investigată | Posibil set de evaluare externă; accesul la imagini este controlat |

**Atenție la alegerea dataseturilor:** UCSF cuprinde **glioame difuze**, nu exclusiv glioblastom. Dacă dorim rezultate specifice glioblastomului, vom identifica subgrupul corespunzător și vom raporta separat numărul de cazuri. De asemenea, segmentările automate din LUMIERE nu vor fi tratate automat drept etichete de adevăr (*ground truth*).

**Acces și licențe:** pentru UCSF este necesară respectarea acordului de utilizare necomercială; pentru BraTS verificăm aprobarea și versiunea, iar pentru Burdenko există condiții de acces controlat la imagini. Nu vom încărca imaginile pacienților în repository.

### 2.3 Articole și resurse științifice inițiale

1. **Isensee et al. — nnU-Net: a self-configuring method for deep learning-based biomedical image segmentation** (Nature Methods, 2021): https://doi.org/10.1038/s41592-020-01008-z
2. **Fields et al. — The University of California San Francisco Adult Longitudinal Post-Treatment Diffuse Glioma MRI Dataset** (Radiology: Artificial Intelligence, 2024): https://pmc.ncbi.nlm.nih.gov/articles/PMC11294954/
3. **LUMIERE dataset: Longitudinal Glioblastoma MRI with expert RANO evaluation** (Scientific Data, 2022): https://doi.org/10.1038/s41597-022-01881-7
4. **Burdenko-GBM-Progression**, documentația colecției TCIA: https://www.cancerimagingarchive.net/collection/burdenko-gbm-progression/
5. **PGSMT — Progression-guided spatiotemporal memory transformers for longitudinal brain tumor segmentation** (Scientific Reports, 2026): https://www.nature.com/articles/s41598-026-53337-2

Bibliografia va fi extinsă cu lucrări despre *image registration*, măsurarea volumelor, erorile de segmentare, analiza seriilor temporale medicale și estimarea incertitudinii.

### 2.4 Ce diferențiază proiectul nostru?

**Contribuție inginerească:** integrarea importului RMN, alinierii, segmentării, analizei volumetrice și vizualizării într-un flux unitar, documentat și testabil.

**Contribuție algoritmică propusă pentru cercetare:** construirea unui modul care verifică **stabilitatea comparației longitudinale** atunci când segmentarea sau alinierea este perturbată. De exemplu, vom testa dacă o modificare mică a măștii produce o schimbare disproporționată a volumului raportat.

**Contribuție experimentală suplimentară:** compararea unor metode simple și a unui model ML pentru estimarea volumului la următoarea examinare. Nu afirmăm că acest lucru este nou în literatura de specialitate sau mai precis decât abordările existente; vom demonstra doar ce rezultă din experimentele noastre.

---

## 3. Proiectarea sistemului

### 3.1 Arhitectura propusă

```mermaid
flowchart TD
    UI[Interfață web React + TypeScript] --> API[API FastAPI]
    API --> IMPORT[Import NIfTI + verificare date]
    IMPORT --> PREP[Preprocesare și aliniere SimpleITK]
    PREP --> SEG[Segmentare: măști existente / model nnU-Net]
    SEG --> LONG[Analiză longitudinală și volume]
    LONG --> VIEW[Vizualizare 2D / 3D și rapoarte]
    LONG --> REL[Analiza fiabilității]
    LONG --> PRED[Predicție experimentală volum viitor]
```

Schema este conceptuală; ordinea exactă a alinierii și segmentării va depinde de formatul datelor și de modelul ales.

### 3.2 Tehnologii și instrumente

| Categorie | Tehnologie / instrument | Rol în proiect | Statut |
|---|---|---|---|
| IDE Python | **PyCharm Community** sau VS Code | Scriere, rulare și depanare backend/AI | Alegem una ca IDE principal |
| IDE frontend | **VS Code** | Dezvoltarea interfeței | Planificat |
| Limbaj backend/AI | **Python 3.x** | Procesare RMN, AI, analiză longitudinală | Planificat |
| Backend | **FastAPI** + Uvicorn | API pentru upload și lansarea procesării | Planificat |
| Frontend | **React + TypeScript** | Interfață și dashboard | Planificat |
| Build frontend | **Vite** | Mediu de dezvoltare frontend | Planificat |
| Vizualizare 2D | **Niivue** (candidat) | Explorare interactivă a fișierelor NIfTI | De validat pe un prototip |
| Vizualizare 3D | **VTK.js** (candidat) | Reprezentare 3D a segmentărilor | Extindere |
| AI / deep learning | **PyTorch**, **MONAI** | Inferență, antrenare/fine-tuning, metrici | Planificat |
| Model segmentare | **nnU-Net v2** (candidat principal) | Segmentarea tumorilor, dacă există model/weights compatibile | De validat |
| Citire RMN | **NiBabel** | Încărcarea fișierelor NIfTI și metadatelor | Planificat |
| Aliniere | **SimpleITK** | Registration / resampling | Planificat |
| Calcul numeric | **NumPy**, SciPy | Volume și prelucrare date | Planificat |
| Analiză tabelară | **pandas** | Organizare rezultate și serii temporale | Planificat |
| Grafice | **Plotly** | Curbe de evoluție și comparații | Planificat |
| Predicție | **scikit-learn** | Regresie, baselines și validare | Experimental |
| Notebook | **JupyterLab** | Explorarea dataseturilor și experimente | Planificat |
| Testare | **pytest** | Teste unitare și de integrare Python | Planificat |
| Calitate cod | **Ruff** | Lint și formatare | Planificat |
| Versionare | **Git + GitHub** | Cod, issue-uri și documentație | Planificat |
| Containere | **Docker** / Docker Compose | Mediu reproductibil, dacă este fezabil | Opțional |
| GPU | GPU local sau **Google Colab / cloud cu GPU** | Inferență sau fine-tuning pentru segmentare | În funcție de resurse |
| Sistem de operare | **Linux** (recomandat) | Dezvoltare și rulare | Recomandat |

**Clarificare:** PyCharm și VS Code sunt instrumente de dezvoltare, nu tehnologii din arhitectura aplicației. Nu trebuie folosite simultan dacă unul este suficient. Versiunile exacte și dependențele vor fi fixate în fișierele de configurare atunci când începem implementarea.

### 3.3 Modele și algoritmi propuși

| Sarcină | Metodă / model | Decizie preliminară |
|---|---|---|
| Segmentare tumorală | **nnU-Net v2**, în ecosistemul PyTorch; MONAI pentru utilitare și evaluare | Pornim de la un model existent, compatibil cu modalitățile și etichetele datasetului; verificăm licența și weights |
| Aliniere între examinări | SimpleITK: înregistrare rigidă / afină, apoi eventual deformabilă | Începem cu varianta rigidă și comparăm cu date deja aliniate |
| Măsurători | Numărarea voxelilor segmentați × volumul voxelului | Implementare proprie, cu verificare numerică |
| Analiza fiabilității | Perturbări controlate ale măștilor, compararea ieșirilor, indicator de sensibilitate | Candidat pentru contribuția proprie |
| Predicție | **Ultima valoare**, extrapolare liniară, **Ridge Regression / Random Forest** | Testăm modele simple înainte de rețele temporale complexe |

**Nu vom antrena un nnU-Net 3D de la zero ca prim pas.** Mai întâi verificăm resursele GPU, disponibilitatea unui model preantrenat potrivit și posibilitatea de inferență pe datele alese. Dacă adaptarea modelului nu este fezabilă, analiza longitudinală rămâne posibilă folosind măști disponibile în dataset.

### 3.4 Cazuri de utilizare

```mermaid
flowchart LR
    User[Utilizator / cercetător]
    User --> A[Selectează pacient anonim]
    User --> B[Încarcă sau selectează examinări RMN]
    User --> C[Pornește segmentarea și alinierea]
    User --> D[Compară T0 și T1]
    User --> E[Explorează secțiuni și măști]
    User --> F[Consultă volume și grafice]
    User --> G[Exportă rezultate]
    User --> H[Rulează predicție experimentală]
```

### 3.5 Structura software propusă

```text
NeuroScope-AI/
├── README.md
├── docs/                 # Documentația celor șase capitole
├── assets/               # Diagrame și capturi proprii
├── backend/              # API FastAPI (ulterior)
├── frontend/             # React + TypeScript (ulterior)
├── src/                  # Module Python: import, registration, AI, analiză
├── notebooks/            # Experimente și explorarea datelor (ulterior)
├── tests/                # Teste automate
├── models/               # Configurații; fără weights mari în Git
└── data/                 # Date locale anonimizate, excluse din Git
```

Nu vom urca în GitHub date medicale, modele mari sau secrete de configurare.

---

## 4. Implementare: funcționalități și etape de dezvoltare

### 4.1 Funcționalități (feature-uri) și apartenența la MVP

**MVP (Minimum Viable Product)** = versiunea minimă funcțională, care demonstrează problema centrală: **compararea a două RMN-uri ale aceluiași pacient și cuantificarea schimbării volumului tumoral**.

| ID | Funcționalitate | Ce va face | Etapă |
|---|---|---|---|
| F01 | Import RMN și măști | Încarcă NIfTI și verifică metadatele | **MVP** |
| F02 | Selectare T0 / T1 | Asociază două examinări aceluiași pacient | **MVP** |
| F03 | Vizualizare 2D | Afișează secțiuni RMN și măști suprapuse | **MVP** |
| F04 | Aliniere spațială | Aliniază imaginile sau verifică alinierea existentă | **MVP** |
| F05 | Calcul volum | Calculează volum în mL pentru fiecare mască | **MVP** |
| F06 | Comparație longitudinală | Calculează diferența absolută și procentuală T0–T1 | **MVP** |
| F07 | Rezultat comparativ | Afișează volumele, imaginile și modificările | **MVP** |
| F08 | Segmentare AI | Generează măști printr-un model preantrenat / adaptat | **Versiunea completă** |
| F09 | Vizualizare 3D | Reconstruiește volumele segmentate în 3D | **Versiunea completă** |
| F10 | Evoluție multi-temporală | Compară T0, T1, T2, T3… și generează grafic | **Versiunea completă** |
| F11 | Modul de fiabilitate | Semnalează sensibilitatea modificărilor la erori | **Versiunea completă / contribuție proprie** |
| F12 | Export raport | Generează raport PDF sau CSV cu rezultatele | **Versiunea completă** |
| F13 | Predicția volumului viitor | Estimează experimental volumul la un moment ulterior | **Extensie experimentală** |

**De ce segmentarea AI nu este în MVP?** Putem construi și testa întâi comparația longitudinală pe **măștile de referință** din UCSF, fără să condiționăm funcționarea aplicației de disponibilitatea imediată a unui model AI. Ulterior integrăm segmentarea automatizată și îi măsurăm impactul asupra rezultatelor.

### 4.2 Fluxul utilizatorului

1. Selectează pacientul anonim din datele locale.
2. Alege cele două examinări (**T0** și **T1**).
3. Aplicația verifică datele și, unde este necesar, le aliniază.
4. Afișează imaginile și segmentările (de referință sau AI).
5. Calculează volumele și variațiile.
6. Prezintă rezultatele în vizualizator și în dashboard.
7. În varianta completă, poate afișa analize pentru mai multe momente și exporta un raport.
8. Experimental, poate calcula o estimare pentru o examinare viitoare, **numai când există suficiente date anterioare**.

### 4.3 Cum va arăta interfața?

Interfața va avea o pagină principală cu selectarea pacientului și a momentelor RMN, un **vizualizator 2D sincronizat** pentru două examinări, suprapunere colorată a măștilor și un panou cu volumele și diferențele calculate. Ulterior adăugăm un grafic temporal, vizualizare 3D, export și o zonă distinctă pentru predicții experimentale. Capturile reale vor apărea în README numai după implementare.

### 4.4 Predicția dimensiunii viitoare a tumorii — extensie experimentală

**Idee:** pe baza volumelor măsurate la **minimum trei momente istorice** și a intervalelor de timp dintre ele, estimăm volumul probabil la un moment ulterior (de exemplu, la următorul control). Un număr mai mare de examinări poate îmbunătăți evaluarea, dar nu garantează o predicție utilă.

- **Intrări:** volumele istorice, datele/intervalele dintre examinări și, dacă sunt suficient de complete, variabile relevante documentate în dataset.
- **Ieșire:** volum estimat (mL), orizontul predicției, comparație cu metode de referință și indicatori de incertitudine, atunci când pot fi estimați corect.
- **Baselines:** ultima valoare cunoscută și extrapolarea liniară în funcție de timp.
- **Modele candidate:** Ridge Regression și Random Forest Regressor, folosind caracteristici temporale agregate (volum anterior, schimbare, ritm de schimbare, interval între investigații).
- **Validare:** simulăm predicții istorice (*backtesting*) folosind doar examinările anterioare momentului prezis, fără a folosi informații din viitor.
- **Limitare majoră:** seturile disponibile sunt relativ mici și tratamentele pot modifica brusc volumul. Modelul poate avea rezultate slabe; acest fapt va fi raportat explicit.

**Nu vom prezenta estimarea drept predicție medicală sigură.** Nu vom confunda volumul viitor al regiunii segmentate cu evoluția biologică sau supraviețuirea pacientului. Dacă datele nu permit evaluarea corectă, feature-ul va rămâne un prototip de cercetare, nu o funcție demonstrată ca performantă.

### 4.5 Ordinea propusă a implementării

- **Etapa 1:** acces la dataset, inventarierea datelor, încărcare și vizualizare NIfTI.
- **Etapa 2:** calcul volume, asociere T0/T1, verificare/aliniere și comparație — **MVP funcțional**.
- **Etapa 3:** integrarea unui model AI de segmentare și evaluarea măștilor produse.
- **Etapa 4:** interfață completă, grafice multi-temporale, 3D, rapoarte.
- **Etapa 5:** experimente pentru fiabilitatea comparațiilor și predicția volumului viitor.

---

## 5. Testare și evaluare

### 5.1 Teste unitare și de integrare

Vor fi dezvoltate teste cu `pytest` pentru: citirea metadatelor, calculul volumului din mască și dimensiunile voxelului, variația procentuală (inclusiv volumul inițial zero), alinierea/coordonatele, asocierea corectă a examinărilor aceluiași pacient și gestionarea fișierelor lipsă sau incompatibile.

Testele de integrare vor verifica fluxul complet de la import la rezultatul afișat și exportul raportului.

### 5.2 Metrici

| Componentă | Metrici / verificări |
|---|---|
| Segmentare AI | Dice, HD95, eroare de volum față de segmentările de referință |
| Aliniere | Metrici de similitudine și/sau repere anatomice, unde există referință; verificare vizuală |
| Comparare longitudinală | Eroarea variației absolute și procentuale față de măștile expert; sensibilitate la perturbări |
| Predicție volum viitor | MAE, RMSE, eroare față de „ultima valoare” și extrapolarea liniară |
| Performanță software | Timp de procesare, utilizare RAM/VRAM, stabilitate |

### 5.3 Protocol experimental

- Împărțim datele în antrenare/validare/testare **la nivel de pacient**, astfel încât un pacient să nu apară în mai multe subseturi.
- Pentru predicție, fiecare exemplu folosește doar **date anterioare** momentului de evaluat.
- Comparăm rezultatele cu metode simple de referință și raportăm și cazurile în care modelele complexe sunt mai slabe.
- Separăm evaluarea măsurătorilor bazate pe **măști expert** de cele bazate pe **măști automate**.
- Nu folosim etichetele de test pentru alegerea hiperparametrilor.
- Documentăm hardware-ul, versiunea modelului, setările și durata experimentelor.

### 5.4 De ce ar putea fi mai bună sau mai slabă soluția?

**Avantaje urmărite:** flux reproductibil, rezultate cantitative clare, comparare la mai multe momente, integrare vizuală și verificări de fiabilitate.

**Posibile dezavantaje:** erori de aliniere, performanță slabă a segmentării pe date noi, puține examinări per pacient pentru predicție, variații induse de tratament, cost GPU și generalizare limitată între spitale/protocoale. Avantajele nu sunt afirmate ca rezultate până la efectuarea experimentelor.

---

## 6. Concluzii și direcții viitoare

La final vom prezenta **rezultatele obținute efectiv**, calitatea segmentărilor și a comparațiilor, performanța aplicației, limitele modelelor și utilitatea sau inutilitatea demonstrată a predicției experimentale.

Vom evidenția contribuția proprie, compromisurile tehnice, problemele întâmpinate și competențele dobândite în AI, procesarea imaginilor, dezvoltare full-stack și evaluare științifică. Concluziile personale vor fi redactate după implementare, nu inventate în această etapă.


---

**Mențiune:** această structură în șase capitole reflectă planul inițial de lucru și poate fi reorganizată pentru documentația finală și prezentarea PowerPoint. Toate funcționalitățile și tehnologiile neimplementate sunt **propuneri**, nu rezultate finalizate.
