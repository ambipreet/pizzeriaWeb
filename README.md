# pizzeriaWeb
ogni sviluppatore deve aggiungere due portate nel proprio menu’:
-sviluppatore a: assegnato al menu’ pizze
-sviluppatore b: assegnato al menu’ dolci
-sviluppatore c: assegnato al menu’ bevande
# 🍕 Pizzeria Bella Napoli — Progetto Web Collaborativo

Applicazione web per la consultazione del menù digitale della **Pizzeria Bella Napoli**, sviluppata in team applicando la metodologia **GitHub Flow** per il controllo di versione e lo sviluppo collaborativo.

---

## 👥 Organizzazione del Team e Ruoli

Il progetto è stato suddiviso tra un **Project Manager** e tre **Sviluppatori**, ognuno responsabile di una sezione specifica del file `index.html` su un branch dedicato:

| Ruolo | Branch di lavoro | Sezione assegnata | Portate inserite |
| :--- | :--- | :--- | :--- |
| **Project Manager (PM)** | `main` | Struttura template, revisione PR e merge | Caffè Espresso (esempio iniziale) |
| **Sviluppatore A** | `menuPizza` | Menù Pizze (`#Pizze`) | Pizza Margherita, Pizza Diavola |
| **Sviluppatore B** | `menuDolci` | Menù Dolci (`#Dolci`) | Pastiera Napoletana, Tiramisuper |
| **Sviluppatore C** | `menuBibite` | Menù Bevande (`#Bevande`) | Spuma, Birra chiara media |

---

## 🔄 Flusso di Lavoro Adottato (GitHub Flow)

1. **Inizializzazione (PM):** Creazione del repository remoto, caricamento del template iniziale (`index.html` e asset) sul branch principale `main` e invito dei collaboratori.
2. **Sviluppo su Branch (Dev A, B, C):** Creazione dei branch descrittivi (`menuPizza`, `menuDolci`, `menuBibite`) a partire da `main` per lavorare in isolamento senza alterare la versione pubblicabile.
3. **Pull Request e Code Review:** Apertura delle Pull Request verso `main` per sottoporre le modifiche alla verifica del Project Manager.
4. **Risoluzione Conflitti e Merge:** Verifica delle modifiche, risoluzione manuale dei conflitti su `index.html` e integrazione finale nel branch `main`.

---

## 📂 Struttura del Repository

```text
pizzeriaWeb/
├── index.html       # Pagina principale con le tre sezioni del menù
├── README.md        # Documentazione del progetto e assegnazione ruoli
└── img/             # Immagini delle portate del menù
