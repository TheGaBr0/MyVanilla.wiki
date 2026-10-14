## Indice

<pre>
📁 Myvanilla Wiki  
├── <a href="Guida‐prima‐volta">🌱 Guida prima volta</a>
├── <a href="Regolamento">📜 Regolamento</a>
├── <a href="Ruoli">🎖️ Ruoli</a> &lt;-- sei qui
├── <a href="Premi-Ottenibili">🎁 Premi ottenibili</a>
├── <a href="Guida-Tecnica-del-Server">⚙️ Guida tecnica server</a> 
├── <a href="Città">🏙️ Città</a>
     ├── <a href="https://github.com/TheGaBr0/MyVanilla/blob/main/costituzione.pdf">📄 Costituzione delle Città</a>
     └── <a href="guerra_tra_città">⚔️ Guerra tra Città</a>
└── <a href="MyVanilla's Brawl">⚔️ MyVanilla's Brawl</a>
</pre>

---

# 🎮 Ruoli su Myvanilla
 
Man mano che i giocatori trascorrono tempo sul server, il loro **tempo di gioco accumulato** aumenta.
Il server monitora automaticamente questo tempo e, una volta raggiunta una certa soglia, **promuove il giocatore a un grado superiore**, sbloccando nuovi vantaggi e privilegi.
 
> ⏱️ Il controllo per una promozione avviene ogni **15 minuti**: nel caso peggiore, questo è il tempo massimo di attesa una volta raggiunta la soglia.
 
Per controllare il proprio tempo di gioco in game: `/playtime`
 
---
 
## ❖ | Membro — *5 giorni di gioco*
 
- Possibilità di scrivere nella `chat-server`
- Accesso al comando `/pp` per applicare particelle alle frecce:
  - `flame` oppure `cherry leaves`
  - È possibile applicare **1 sola particella** alla volta
- Accesso alle **missioni di livello 6 e superiore**
- Visione facilitata dell'ultimo accesso di un giocatore con `/ptstats <nickname>`
---
 
## ✦ | Membro+ — *15 giorni di gioco*
 
Include tutti i vantaggi del **Membro**, più:
 
- Nuove particelle applicabili anche ai **piedi**: `Wax on`, `Wax off`, `soul`
  - È possibile applicare **2 particelle** alla volta
- Ordinamento dell'inventario con `SHIFT + TASTO DESTRO` su uno spazio vuoto
- Blocchi di claim guadagnati all'ora aumentati a **100** *(default: 80)*
- Possibilità di avviare **2 missioni in contemporanea** invece di 1
---
 
## ✹ | Veterano — *40 giorni di gioco*
 
Include tutti i vantaggi del **Membro+**, più:
 
- Nuove particelle applicabili anche alla **spada**: `totem of undying`, `raid_omen`
  - È possibile applicare **3 particelle** alla volta
- Ordinamento degli inventari di **casse** (enderchest, shulker, ecc.) con `SHIFT + TASTO DESTRO` su uno spazio vuoto
- Blocchi di claim guadagnati all'ora aumentati a **120**
- **Riscatto automatico** dei premi giornalieri *(senza bisogno di `/claimrewards`)*
- Votare garantisce l'uso del `/back` per una settimana invece che per 3 giorni.
---

## ✪ | Elite — *80 giorni di gioco*
 
Include tutti i vantaggi del **Membro+**, più:
 
- Nuove particelle applicabili quando si **subisce danno**: `heart`
  - È possibile applicare **4 particelle** alla volta
- Blocchi di claim guadagnati all'ora aumentati a **150**
- Possibilità di usare 1 ora di [fly temporanea](#fly-temporanea) alla settimana nei claim
---
 
## 🔵 Cercatore — *Ruolo speciale*
 
Chi trova **tutte le meraviglie** posizionate nel mondo normale diventa **Cercatore**.
 
- Tag Cercatore (Vedi il comando `/tags`)
- Possibilità di usare 20 minuti di [fly temporanea](#fly-temporanea) alla settimana nei claim

---

## 🌾 Farmer — *Ruolo speciale*

Chi completa **tutte le missioni dell'agricoltura** diventa **Farmer**.

- Tag Farmer (Vedi il comando `/tags`)
- **Zappa di netherite** esclusiva, senza incantesimi: le piantagioni raccolte con essa vengono **ripiantate automaticamente**

---

## ⚔️ Hunter — *Ruolo speciale*

Chi completa **tutte le missioni del combattimento** diventa **Hunter**.

- Tag Hunter (Vedi il comando `/tags`)
- **Spada di netherite** esclusiva, senza incantesimi: ogni colpo inferto a una qualsiasi entità ha il **25% di probabilità di curarti**

---

## ⛏️ Miner — *Ruolo speciale*

Chi completa **tutte le missioni del minatore** diventa **Miner**.

- Tag Miner (Vedi il comando `/tags`)
- **Piccone di netherite** esclusivo con **Unbreaking V**: scava **3 blocchi alla volta**

---

## 🪓 Lumberjack — *Ruolo speciale*

Chi completa **tutte le missioni del boscaiolo** diventa **Lumberjack**.

- Tag Lumberjack (Vedi il comando `/tags`)
- **Ascia di netherite** esclusiva con **Unbreaking V**: abbatte **l'intero albero con un solo colpo** *(accovacciati per tagliare un singolo blocco)*

---

## ✈️ Fly temporanea

Alcuni ruoli ricevono ogni settimana un **credito di volo**, utilizzabile per volare liberamente nei claim.

Il credito viene assegnato automaticamente ogni **lunedì**, a patto che il giocatore sia stato online almeno una volta nella settimana precedente.

| Ruolo | Credito settimanale |
|-------|-------------------|
| ✪ Elite | 60 minuti |
| 🔵 Cercatore | 20 minuti |

> I crediti non utilizzati si accumulano settimana dopo settimana.

### Come funziona

Il sistema della fly temporanea funziona in due fasi:

1. Con `/flycredit <minuti>` scegli quanti minuti del tuo credito vuoi utilizzare.
2. Una volta confermato, ottieni il permesso di usare `/claimfly` per il tempo selezionato.

Esempio:
- `/flycredit 30` → sblocca l'uso di `/claimfly` per 30 minuti.

> ⏳ Il timer parte immediatamente dopo l'uso di `/flycredit` e continua a scorrere anche se vai offline.

Durante il tempo scelto puoi attivare o disattivare liberamente il volo con `/claimfly`.

---

#### Comandi

- `/flycreditinfo` — mostra il credito di volo disponibile
- `/flycredit <minuti>` — consuma parte del credito e abilita `/claimfly` per quel tempo
- `/claimfly` — attiva/disattiva il volo finché il tempo acquistato è ancora attivo

---

#### Dove puoi volare

Puoi usare il volo:
- nei tuoi claim personali
- nei claim dove sei trustato come **builder** o **manager**



