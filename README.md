# 🏭 Dimensionamento e Ottimizzazione di Apparecchiature Chimiche

Benvenuto/a in questa repository! Qui ho raccolto i modelli di calcolo e dimensionamento sviluppati su **Microsoft Excel** durante il corso di *Tecnologie per il Controllo dell’Inquinamento* (Università degli Studi della Campania "Luigi Vanvitelli").

L'obiettivo di questo progetto è dimostrare l'applicazione pratica di metodi numerici, bilanci di materia/energia e strumenti di ottimizzazione per la risoluzione di problemi reali di ingegneria chimica e ambientale.

## 🛠️ Competenze e Strumenti Utilizzati
* **Software:** Microsoft Excel (formule avanzate, elaborazione dati).
* **Ottimizzazione:** Utilizzo del *Risolutore di Excel* per la minimizzazione dei costi operativi/costruttivi.
* **Metodi Numerici:** Implementazione dei metodi di integrazione di *Cavalieri-Simpson* e dei *Trapezi*.
* **Ingegneria di Processo:** Bilanci di materia ed energia, analisi di sensibilità, termodinamica degli scambiatori e delle colonne.

---

## 📂 I Progetti

### 1. Colonna di Assorbimento Gas-Liquido (`Assorbimento_N1.xlsx`)
Modello per il dimensionamento di una colonna di assorbimento atta a rimuovere un inquinante da una miscela gassosa.
* **Cosa contiene:** Calcolo rigoroso dell'altezza della colonna tramite implementazione numerica del metodo di Cavalieri-Simpson e confronto con il metodo dei Trapezi.
* **Analisi di Sensibilità:** Valutazione dell'impatto sull'altezza della colonna al variare delle frazioni molari in ingresso/uscita ($x_a$, $y_a$) e del Fattore di Maggiorazione (F.M.).

### 2. Accoppiamento Assorbimento-Desorbimento (`Assorbimento_N2.xlsx`)
Progettazione di un sistema integrato in cui il solvente liquido utilizzato per l'assorbimento viene successivamente rigenerato in una colonna di desorbimento (stripping).
* **Cosa contiene:** Dimensionamento simultaneo delle due colonne.
* **Ottimizzazione (Risolutore):** Ricerca della **condizione operativa ottimale globale**. Tramite il Risolutore di Excel è stato calcolato il valore esatto della concentrazione di inquinante nel liquido ($x_a$) in grado di minimizzare la somma delle altezze delle due colonne, riducendo così al minimo i costi costruttivi dell'impianto.

### 3. Evaporatore a Multiplo Effetto (`Evaporazione.xlsx`)
Dimensionamento e confronto tecnico-energetico di un sistema di evaporazione a tre effetti per la concentrazione di una soluzione.
* **Cosa contiene:** Calcolo della portata di vapore di rete, delle superfici di scambio e dell'acqua di condensazione necessaria.
* **Business/Energy Value:** Il modello confronta le configurazioni in *Equicorrente* e *Controcorrente*, dimostrando matematicamente i vantaggi di quest'ultima (es. **risparmio di oltre il 18%** sul consumo vitale di acqua di raffreddamento e quasi il 10% di vapore di rete).

### 4. Torre di Raffreddamento (`Raffreddamento_9CFU.xlsx`)
Dimensionamento termodinamico di una torre di raffreddamento ad acqua ad umidità variabile.
* **Cosa contiene:** Tracciamento della curva di saturazione e della retta di lavoro. Calcolo dell'altezza della torre (tramite Cavalieri-Simpson) e studio dei profili di temperatura e portata del gas lungo l'asse.
* **Gestione Acque:** Calcolo delle portate di reintegro (make-up) e di spurgo (blowdown), confrontando un approccio di calcolo semplificato con un bilancio di materia rigoroso lato gas.

---

## 🚀 Come visualizzare i file
I file Excel presenti in questa repository sono pronti all'uso. Essendo file complessi contenenti iterazioni e grafici, si consiglia di scaricarli in locale:
1. Clicca sul file `.xlsx` di tuo interesse.
2. Clicca sul pulsante **Download** (oppure `Raw`) in alto a destra.
3. Apri il file con Microsoft Excel.

*Nota: Le relazioni descrittive complete in formato Word sono allegate per fornire il contesto teorico e le tracce dei problemi.*

---
**Autore:** Anna Vitale  
**Contatti:** [Anna Vitale - LinkedIn](https://www.linkedin.com/in/anna-vitale-7a37a73b4)