# 📐 Vizualizator și Evaluator de Formule Matematice

**Aplicație C++ pentru parsarea, evaluarea și renderarea grafică 2D a expresiilor și formulelor matematice complexe.**

Proiect realizat de: **Brezuleanu Petru Giuliano**

---

## 📋 Cuprins
1. [Despre Proiect](#-despre-proiect)
2. [Caracteristici Principale](#-caracteristici-principale)
3. [Tehnologii Utilizate](#-tehnologii-utilizate)
4. [Arhitectura și Logica de Parsare](#-arhitectura-și-logica-de-parsare)
   - [Suport pentru Operatori și Funcții](#suport-pentru-operatori-și-funcții)
   - [Renderarea Grafică Tipografică](#renderarea-grafică-tipografică)
5. [Structura Codului Sursă](#-structura-codului-sursă)
6. [Instrucțiuni de Compilare și Rulare](#-instrucțiuni-de-compilare-și-rulare)
7. [Set de Teste și Demonstrație Video](#-set-de-teste-și-demonstrație-video)

---

## 💡 Despre Proiect

**Vizualizator Formule** este o aplicație dezvoltată în **C++** proiectată pentru a procesa expresii matematice arbitrar de complexe, a le parsa sintactic sub formă de arbore și a le afișa grafic într-un format tipografic elegant (similar cu LaTeX / editoarele moderne de formule). 

Sistemul rezolvă problema afișării lizibile a fracțiilor supraetajate, radocalilor extinși, exponenților anidați și funcțiilor matematice cu paranteze dinamice.

---

## ⭐ Caracteristici Principale

- **Parsare Sintactică Robustă**:
  - Construirea arborelui de analiză sintactică (Parse Tree) pentru expresii cu adâncime nelimitată de paranteze și operatori.
- **Renderare Grafică 2D (Stil Tipografic/LaTeX)**:
  - Afișarea vizuală cu linii de fracție calibrate, linii de radical ajustabile pe înălțime și paranteze scalabile dinamic.
- **Suport Matematic Extins**:
  - Operatori aritmetici: `+`, `-`, `*`, `/`, `^` (ridicare la putere).
  - Funcții trigonometrice: `sin`, `cos`, `tg`, `ctg`.
  - Funcții logaritmice & algebrice: `ln` (logaritm natural), `lg` (logaritm în baza 10), `rad` (rădăcină pătrată / radical), `abs` (valoare absolută).
  - Simboluri matematice avansate: Limite (`lim`), Derivate (`f'(x)`), Sume (`sum`), Integrale (`integr`).
- **Evaluare & Simulare**:
  - Calculul numeric al expresiilor atunci când componentele sunt constante sau variabile date.

---

## 🛠 Tehnologii Utilizate

| Componentă | Tehnologie / Instrument | Descriere |
|---|---|---|
| **Limbaj Core** | C++ | Parsare de expresii, structuri de date arborescente și algoritmi grafici |
| **GUI & Grafică** | C++ Graphics Engine | Desenați primitivelor grafice (linii, texte, paranteze, fracții) |
| **IDE & Project** | Code::Blocks (`.cbp`) | Mediu de dezvoltare și compilare cross-platform |

---

## 🏗 Arhitectura și Logica de Parsare

### Suport pentru Operatori și Funcții

Expresiile introduse ca text (ASCII) sunt transformate într-un arbore de sintaxă abstractă (AST).

```text
Exemplu expresie text:
(((4.7^2.3+(5.6/(1.4^3.1)))^2.75)-((6.8^3.5/(2.1^2.2))+(8.9/(3.2^2+4.5^1.5))))^2
```

Sistemul identifică automat:
1. **Prioritatea operatorilor**: `^` $\rightarrow$ `*`, `/` $\rightarrow$ `+`, `-`.
2. **Funcțiile cu paranteze**: `rad(...)`, `sin(...)`, `ln(...)`, `abs(...)`.
3. **Structurile supraetajate**: Împărțirile `/` devin fracții formate din numărător (sus) și numitor (jos).

### Renderarea Grafică Tipografică

Fiecare nod din arborele sintactic își calculează dimensiunile grafice ($latime, inaltime$) necesare desenării pe ecran:
- **Fracție**: Trasează linia orizontală de fracție și poziționează numărătorul centrat deasupra și numitorul dedesubt.
- **Radical**: Trasează simbolul $\sqrt{\quad}$ extinzând linia orizontală pe întreaga lățime a expresiei de sub radical.
- **Putere**: Poziționează exponentul micșorat în colțul dreapta-sus al bazei.

---

## 📁 Structura Codului Sursă

```
.
├── Set de Teste.txt                # Set complet de expresii matematice extrem de complexe pentru testare
├── Presentation Video on YT.txt    # Link-ul către clipul video de demonstrație pe YouTube
├── README.md                       # Documentația prezentă
├── .gitignore                      # Fișiere binare și build Code::Blocks excluse din Git
│
└── Proiect/                        # Proiectul C++ principal
    ├── main.cpp                    # Codul sursă C++ (Parsare, Arbore AST, Renderare Grafică)
    ├── background.jpg              # Fundal grafic utilizat în interfață
    ├── test.cbp                    # Fișierul de proiect Code::Blocks
    ├── citire.in                   # Fișierul de intrare pentru expresia matematică
    └── citire.out                  # Fișierul de ieșire / rezultate
```

---

## 🚀 Instrucțiuni de Compilare și Rulare

### Compilare cu Code::Blocks
1. Deschideți fișierul de proiect **`Proiect/test.cbp`** în Code::Blocks.
2. Apăsați **`Build and Run`** (tasta `F9`).

### Compilare din Linia de Comandă (g++)
Asigurați-vă că aveți un compilator C++ instalat:
```bash
cd Proiect
g++ -O2 main.cpp -o VizualizatorFormule
./VizualizatorFormule
```

---

## 🧪 Set de Teste și Demonstrație Video

### Exemple de Formule Testate (din `Set de Teste.txt`)
- **Expresie cu fracții și radicali anidați**:
  ```text
  rad(rad(rad(sin(ln(tg(ctg(lg(10))))+b^rad(1/n)+c/2^2))-(a+b)))
  ```
- **Expresie cu integrale și limite**:
  ```text
  ((rad(10)*(1/(1+sum(i/2+1/2*(i^2)`+1/i+integr(1+a/b))(2)+sin(a/b))))/2)^(lim(f(x+2)/g(x/2)))^2
  ```

### 🎬 Demonstrație Video YouTube
Puteți viziona un video demonstrativ al aplicației în acțiune accesând link-ul:  
👉 **[Clip Prezentare YouTube Vizualizator Formule](https://www.youtube.com/watch?v=Iza_GjHeygE)**
