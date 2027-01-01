# Prossimi Allenamenti — da importare su Garmin

Scritto da Claude Chat, letto da Claude Code che importa le sessioni su Garmin.
Claude Code chiede sempre conferma prima di importare.
Dopo l'import segna la sessione come "✅ importata".

## Formato dal 26/10/2026 — sessioni SENZA giorno

Le sessioni di una settimana non hanno più un giorno: Leonardo decide quando farle.
Ogni sessione ha `Settimana:` (il lunedì) e `Sessione:` al posto di `Data:`. Vengono caricate nella
libreria Garmin senza data (nome con prefisso `S<n> · `). Il lungo ha tre versioni equivalenti
(`-lungo-corsa`, `-lungo-bici`, `-lungo-skimo`): ne fai una. Le gare e le sessioni con giorno fisso
restano con `Data:`.

```
Settimana: YYYY-MM-DD
Sessione: S<n>-<nome>
Blocco: Restart | Base | Aerobico | Specifico | Picco | Taper | Test
Tipo: corsa easy | corsa qualità | long trail | hiking | bici | forza
Distanza: X km (o Durata: X min)
FC target: < XXX bpm
Note: dettagli
Stato: da importare
```

---

## Formato (sessioni con giorno fisso)

```
Data: YYYY-MM-DD
Blocco: Restart | Base | Aerobico | Specifico | Picco | Taper | Test
Tipo: corsa easy | corsa qualità | long trail | hiking | bici | forza
Distanza: X km (o Durata: X min)
FC target: < XXX bpm
Note: dettagli
Stato: da importare
```

---

## BLOCCO: Restart — Settimana 2 (8–13 settembre 2026)

Data: 2026-09-08
Blocco: Restart
Tipo: corsa easy
Distanza: 6 km
FC target: < 145 bpm
Note: pre-test AeT
Stato: ✅ importata (workout_id 1684303573, automatico il 01/09/2026)

Data: 2026-09-09
Blocco: Restart
Tipo: forza
Durata: 50 min
Note: Palestra Giorno 3 — Leg Curl Prono · Affondi · Nordic Curl · Spinte panca · Croci · Curl cavo · ABS
Stato: ✅ importata (workout_id 1684303576, automatico il 01/09/2026)

Data: 2026-09-10
Blocco: Restart
Tipo: corsa qualità
Riscaldamento: 15 min FC 110-130 bpm
Ripetute: 60 min FC 135-148 bpm (TEST AeT — nota passo medio e FC media)
Defaticamento: 10 min FC < 125 bpm
Note: usa file test_AeT.fit su Garmin · riporta risultato a Claude Chat
Stato: ✅ importata (workout_id 1684303580, automatico il 01/09/2026)

Data: 2026-09-12
Blocco: Restart
Tipo: corsa easy
Distanza: 8 km
FC target: < AeT misurata il 10/09
Stato: ✅ importata (workout_id 1684303606, automatico il 01/09/2026)

Data: 2026-09-13
Blocco: Restart
Tipo: bici
Durata: 45 min
FC target: < 140 bpm
Note: recupero attivo post-test
Stato: ✅ importata (workout_id 1684303619, automatico il 01/09/2026)

---

## BLOCCO: Restart — Settimana 3 (15–20 settembre 2026)

Data: 2026-09-15
Blocco: Restart
Tipo: corsa qualità
Riscaldamento: 15 min facile
Ripetute: 30 min al massimo sforzo sostenibile (TEST AnT — FC media = AnT)
Defaticamento: 10 min facile
Note: riporta FC media dei 30 min a Claude Chat
Stato: ✅ importata (workout_id 1693529278, automatico il 10/09/2026)

Data: 2026-09-17
Blocco: Restart
Tipo: corsa easy
Distanza: 6 km
FC target: < AeT misurata
Note: scarico post-AnT
Stato: ✅ importata (workout_id 1693529294, automatico il 10/09/2026)

Data: 2026-09-19
Blocco: Restart
Tipo: corsa easy
Distanza: 8 km
FC target: < AeT misurata
Stato: ✅ importata (workout_id 1693529296, automatico il 10/09/2026)

Data: 2026-09-20
Blocco: Restart
Tipo: bici
Durata: 30 min
FC target: < 135 bpm
Stato: ✅ importata (workout_id 1693529299, automatico il 10/09/2026)

---

## BLOCCO: Restart — Settimana 4 (22–27 settembre 2026)

Data: 2026-09-22
Blocco: Restart
Tipo: corsa easy
Distanza: 8 km
FC target: < AeT misurata
Stato: ✅ importata (workout_id 1701884895, automatico il 18/09/2026)

Data: 2026-09-23
Blocco: Restart
Tipo: forza
Durata: 50 min
Note: Palestra Giorno 2 — Lat Machine · Pulley · Trazioni EPS · Chest Press · Shoulder Press · Alzate · ABS
Stato: ✅ importata (workout_id 1701884899, automatico il 18/09/2026)

Data: 2026-09-24
Blocco: Restart
Tipo: corsa easy
Distanza: 8 km
FC target: < AeT misurata
Note: ultimi 15 min a AeT bpm
Stato: ✅ importata (workout_id 1701884903, automatico il 18/09/2026)

Data: 2026-09-25
Blocco: Restart
Tipo: bici
Durata: 50 min
FC target: < 145 bpm
Stato: ✅ importata (workout_id 1701884906, automatico il 18/09/2026)

Data: 2026-09-26
Blocco: Restart
Tipo: long trail
Distanza: 10 km
FC target: < AeT misurata
Note: ~400m D+ · bastoncini · mangia ogni 45 min · ISCRIVITI LAVAREDO 80K 2027
Stato: ✅ importata (workout_id 1701884909, automatico il 18/09/2026)

Data: 2026-09-27
Blocco: Restart
Tipo: hiking
Durata: 60 min
Note: back-to-back leggero
Stato: ✅ importata (workout_id 1701884913, automatico il 18/09/2026)

---

### BLOCCO: Base — Settimana 5 (29 set–4 ott 2026) · 30 km · Tipo: B

> ⚡ INIZIANO HILL SPRINTS + ME ogni settimana da ora in poi

Data: 2026-09-29
Blocco: Base
Tipo: corsa qualità
Riscaldamento: 15 min FC < 141 bpm
Ripetute: 6x8sec recupero 3min
Defaticamento: 10 min FC < 141 bpm
Note: Hill Sprints S1 — trova una salita ≥20% di pendenza · sforzo MASSIMO in ogni ripetuta · stop se non riesci a mantenere la distanza delle prime
Stato: ✅ importata (workout_id 1714403604, confermato in chat 29/09/2026)

Data: 2026-09-30
Blocco: Base
Tipo: forza
Durata: 60 min
Note: Palestra Giorno 2 — Lat Machine · Pulley · Trazioni EPS · Chest Press · Shoulder Press · Alzate · ABS + Core #1: plank 3×45sec · bird-dog 3×10 per lato
Stato: ✅ importata (workout_id 1708926412, automatico il 25/09/2026)

Data: 2026-10-01
Blocco: Base
Tipo: corsa easy
Distanza: 7 km
FC target: < 141 bpm (Z1)
Note: Easy Z1 · alla fine: 3×150m discesa veloce controllata (pick-up DH) · recupero salendo piano in 2 min
Stato: ✅ importata (workout_id 1708926420, automatico il 25/09/2026)

Data: 2026-10-02
Blocco: Base
Tipo: corsa qualità
Durata: 45 min
FC target: < 141 bpm cardiovascolare (la fatica sarà muscolare locale)
Note: ME Workout #1 — zaino 5 kg · salita con 25-35% pendenza · cammina/corri su per 20 min continuativi · le gambe devono bruciare, il cuore no · Core #2 dopo: plank + crunch obliqui
Stato: ✅ importata (workout_id 1708926428, automatico il 25/09/2026)

Data: 2026-10-03
Blocco: Base
Tipo: long trail
Distanza: 9 km
FC target: < 141 bpm (Z1) · ultimi 15 min opzionali fino a 153 bpm (Z2)
Note: Prima uscita trail con zaino gara + bastoncini · 400-500m D+ · mangia ogni 40-45 min (30-40g CHO/ora) · pesa prima e dopo (sweat test baseline)
Stato: ✅ importata (workout_id 1708926434, automatico il 25/09/2026)

Data: 2026-10-04
Blocco: Base
Tipo: hiking
Durata: 60 min
FC target: < 130 bpm
Note: Recovery · alla fine: 3×150m discesa veloce (secondo DH pick-up della settimana)
Stato: ✅ importata (workout_id 1708926439, automatico il 25/09/2026)

---

### BLOCCO: Base — Settimana 6 (6–11 ott 2026) · 33 km · Tipo: B

Data: 2026-10-06
Blocco: Base
Tipo: corsa qualità
Riscaldamento: 15 min FC < 141 bpm
Ripetute: 7x8sec recupero 3min
Defaticamento: 10 min FC < 141 bpm
Note: Hill Sprints S2 — stessa salita della settimana scorsa per confrontare la distanza
Stato: ✅ importata (workout_id 1714403612, confermato in chat 29/09/2026)

Data: 2026-10-07
Blocco: Base
Tipo: forza
Durata: 60 min
Note: Palestra Giorno 3 — Leg Curl Prono · Affondi camminata · Nordic Curl · Spinte panca · Croci · Curl cavo · ABS + Core #1
Stato: ✅ importata (workout_id 1716511843, automatico il 02/10/2026)

Data: 2026-10-08
Blocco: Base
Tipo: corsa easy
Distanza: 8 km
FC target: < 141 bpm
Note: Easy Z1 · 3×150m DH pick-up alla fine
Stato: ✅ importata (workout_id 1716511857, automatico il 02/10/2026)

Data: 2026-10-09
Blocco: Base
Tipo: corsa qualità
Durata: 50 min
Note: ME Workout #2 — zaino 6 kg · salita 25-35% · 22 min continuativi · Core #2 dopo
Stato: ✅ importata (workout_id 1716511874, automatico il 02/10/2026)

Data: 2026-10-10
Blocco: Base
Tipo: long trail
Distanza: 11 km
FC target: < 141 bpm (Z1) · ultimi 15 min Z2
Note: ~550m D+ · bastoncini + vest · CHO ogni 40 min · pesa prima/dopo
Stato: ✅ importata (workout_id 1716511880, automatico il 02/10/2026)

Data: 2026-10-11
Blocco: Base
Tipo: hiking
Durata: 75 min
Note: 3×150m DH pick-up · Recovery
Stato: ✅ importata (workout_id 1716511887, automatico il 02/10/2026)

---

### BLOCCO: Base — Settimana 7 (13–18 ott 2026) · 36 km · Tipo: B

Data: 2026-10-13
Blocco: Base
Tipo: corsa qualità
Riscaldamento: 15 min FC < 141 bpm
Ripetute: 7x10sec recupero 3min
Defaticamento: 10 min FC < 141 bpm
Note: Hill Sprints S3 — NON eseguiti: martedì 13/10 è stato fatto il Test AeT #2 (9.3 km · FC media 139 bpm · passo medio 6:11/km). Gli Hill Sprints S3 slittano a S8 (20/10)
Stato: ⛔ non eseguita — sostituita dal Test AeT #2 del 13/10 (workout_id 1714403620, mai eseguito)

Data: 2026-10-14
Blocco: Base
Tipo: forza
Durata: 60 min
Note: Palestra Giorno 1 — Adductor · Squat bilanciere · Hip Thrust · Leg Extension · Calf · ABS + Core #1 · incrementa pesi rispetto a S5
Stato: ✅ importata (workout_id 1723911317, automatico il 09/10/2026)

Data: 2026-10-15
Blocco: Base
Tipo: corsa easy
Distanza: 9 km
FC target: < 141 bpm
Note: Easy Z1 · 4×150m DH pick-up alla fine
Stato: ✅ importata (workout_id 1723911325, automatico il 09/10/2026)

Data: 2026-10-16
Blocco: Test
Tipo: corsa qualità
Riscaldamento: 15 min FC 110-130 bpm
Ripetute: 60 min FC 135-148 bpm (Test AeT #2 — stesso percorso del 10 set · confronta passo medio)
Defaticamento: 10 min FC < 125 bpm
Note: NON eseguito il 16/10: il Test AeT #2 è stato fatto martedì 13/10 (9.3 km · FC media 139 bpm · passo medio 6:11/km vs 6:56/km di settembre)
Stato: ⛔ non eseguita — test già fatto il 13/10 (workout_id 1723911327, mai eseguito)

Data: 2026-10-17
Blocco: Base
Tipo: bici
Durata: 75 min
FC target: < 145 bpm
Note: Z2 bassa · sera · recupero attivo
Stato: ✅ importata (workout_id 1723911334, automatico il 09/10/2026)

Data: 2026-10-18
Blocco: Base
Tipo: long trail
Distanza: 13 km
FC target: < 141 bpm · ultimi 20 min Z2
Note: ~650m D+ · bastoncini + vest · CHO ogni 40 min · 40g/ora
Stato: ✅ importata (workout_id 1723911341, automatico il 09/10/2026)

---

### BLOCCO: Base — Settimana 8 (20–25 ott 2026) · 36 km · Tipo: B
> Ripresa dopo lo scarico di fatto di S7 · Trail del Cinghiale rinunciato (17/10) · la progressione del Base prosegue

Data: 2026-10-20
Blocco: Base
Tipo: corsa qualità
Riscaldamento: 15 min FC < 141 bpm
Ripetute: 7x10sec recupero 3min
Defaticamento: 10 min FC < 141 bpm
Note: Hill Sprints S3 — è il passo saltato in S7 (martedì scorso hai fatto il Test AeT) · sforzo MASSIMO · stessa salita delle settimane scorse
Stato: ✅ importata (workout_id 1732433378, automatico il 17/10/2026)

Data: 2026-10-21
Blocco: Base
Tipo: forza
Durata: 60 min
Note: Palestra Giorno 1 — Adductor · Squat bilanciere · Hip Thrust · Leg Extension · Calf · ABS + Core #1 (Giorno 1 saltato in S7)
Stato: ✅ importata (workout_id 1732433382, automatico il 17/10/2026)

Data: 2026-10-22
Blocco: Base
Tipo: corsa easy
Distanza: 7 km
FC target: < 141 bpm
Note: Easy Z1 · 3×150m DH pick-up alla fine
Stato: ✅ importata (workout_id 1732433383, automatico il 17/10/2026)

Data: 2026-10-23
Blocco: Base
Tipo: forza
Durata: 55 min
Note: ME Workout #3 su SCALA INFINITA in palestra — 10 min riscaldamento lento + 24 min continui con zaino 7 kg (gradini alternati, senza appoggiarti ai corrimano) + 10 min defaticamento lento · FC 130-150 (oltre 155 rallenta) · le gambe devono bruciare, il cuore no · Core #2 dopo
Stato: ✅ importata (workout_id 1736488810, automatico il 20/10/2026)

Data: 2026-10-24
Blocco: Base
Tipo: long trail
Distanza: 16 km
FC target: < 141 bpm (Z1) · ultimi 20 min Z2
Note: ~650m D+ · bastoncini + vest · CHO ogni 40 min · 40g/ora
Stato: ✅ importata (workout_id 1732433386, automatico il 17/10/2026)

Data: 2026-10-25
Blocco: Base
Tipo: hiking
Durata: 75 min
FC target: < 130 bpm
Note: Recovery · 3×150m DH pick-up alla fine
Stato: ✅ importata (workout_id 1732433387, automatico il 17/10/2026)

---

### BLOCCO: Base — Settimana 9 (26 ott–1 nov 2026) · 40 km · Tipo: B
> 2ª settimana di carico · nessuna gara · sessioni senza giorno: scegli tu quando farle (una sola sessione dura al giorno)

Settimana: 2026-10-26
Sessione: S9-hill-sprints
Blocco: Base
Tipo: corsa qualità
Riscaldamento: 15 min FC < 141 bpm
Ripetute: 8x12sec recupero 3min
Defaticamento: 10 min FC < 141 bpm
Note: Hill Sprints #4 — sforzo MASSIMO · stop se non raggiungi più la distanza delle prime ripetute
Stato: ✅ importata (workout_id 1742127286, automatico il 26/10/2026)

Settimana: 2026-10-26
Sessione: S9-me
Blocco: Base
Tipo: forza
Durata: 55 min
Note: ME Workout #4 su SCALA INFINITA in palestra — 10 min riscaldamento lento + 25 min continui con zaino 7 kg (gradini alternati, senza appoggiarti ai corrimano) + 10 min defaticamento lento · FC 130-150 (oltre 155 rallenta) · le gambe devono bruciare, il cuore no · Core #2 dopo
Stato: ✅ importata (workout_id 1742127297, automatico il 26/10/2026)

Settimana: 2026-10-26
Sessione: S9-palestra
Blocco: Base
Tipo: forza
Durata: 60 min
Note: Palestra Giorno 2 — Lat Machine · Pulley · Trazioni EPS · Chest Press · Shoulder Press · Alzate laterali · ABS + Core #1
Stato: ✅ importata (workout_id 1742127299, automatico il 26/10/2026)

Settimana: 2026-10-26
Sessione: S9-easy-1
Blocco: Base
Tipo: corsa easy
Distanza: 8 km
FC target: < 141 bpm
Note: Easy Z1 · 3×150m DH pick-up alla fine
Stato: ✅ importata (workout_id 1742127307, automatico il 26/10/2026)

Settimana: 2026-10-26
Sessione: S9-hiking
Blocco: Base
Tipo: hiking
Durata: 90 min
FC target: < 130 bpm
Note: Recovery · 3×150m DH pick-up alla fine
Stato: ✅ importata (workout_id 1742127312, automatico il 26/10/2026)

Settimana: 2026-10-26
Sessione: S9-lungo-corsa
Blocco: Base
Tipo: long trail
Distanza: 19 km
FC target: < 141 bpm (Z1) · ultimi 20 min Z2
Note: LUNGO (versione corsa) · ~800m D+ · bastoncini + vest · CHO ogni 40 min (40g/ora) · alternative equivalenti: bici o scialpinismo
Stato: ✅ importata (workout_id 1742127319, automatico il 26/10/2026)

Settimana: 2026-10-26
Sessione: S9-lungo-bici
Blocco: Base
Tipo: bici
Durata: 220 min
FC target: < 147 bpm
Note: LUNGO (versione bici) · ~1300m D+ · Z2 FC<147 · 1,3× il tempo del trail (niente impatto) · CHO ogni 40 min
Stato: ✅ importata (workout_id 1742127322, automatico il 26/10/2026)

Settimana: 2026-10-26
Sessione: S9-lungo-skimo
Blocco: Base
Tipo: hiking
Durata: 170 min
FC target: < 147 bpm
Note: LUNGO (versione scialpinismo) · ~2250m D+ · FC<147 (ultimi 20 min fino all'AeT) · stesso tempo del trail · solo se c'è neve
Stato: ✅ importata (workout_id 1742127324, automatico il 26/10/2026)


### BLOCCO: Base — Settimana 10 (2–8 nov 2026) · 22 km · Tipo: R (SCARICO)
> Chiude il ciclo 2:1 (S8-S9) · metà reps, una sola palestra, niente ME né Z3-4

Settimana: 2026-11-02
Sessione: S10-hill-sprints
Blocco: Base
Tipo: corsa qualità
Riscaldamento: 15 min FC < 141 bpm
Ripetute: 4x8sec recupero 3min
Defaticamento: 10 min FC < 141 bpm
Note: Hill Sprints dimezzati — sforzo MASSIMO · stop se non raggiungi più la distanza delle prime ripetute · metà reps (scarico)
Stato: ✅ importata (workout_id 1751921510, automatico il 04/11/2026)

Settimana: 2026-11-02
Sessione: S10-palestra
Blocco: Base
Tipo: forza
Durata: 40 min
Note: Palestra Giorno 3 RIDOTTA · solo 2 esercizi principali + Core #1 · carichi ridotti del 30%
Stato: ✅ importata (workout_id 1751921516, automatico il 04/11/2026)

Settimana: 2026-11-02
Sessione: S10-easy-1
Blocco: Base
Tipo: corsa easy
Distanza: 4 km
FC target: < 135 bpm
Note: Easy Z1
Stato: ✅ importata (workout_id 1751921519, automatico il 04/11/2026)

Settimana: 2026-11-02
Sessione: S10-lungo-corsa
Blocco: Base
Tipo: long trail
Distanza: 12 km
FC target: < 135 bpm
Note: LUNGO (versione corsa) · ~450m D+ · bastoncini + vest · CHO ogni 40 min (40g/ora) · alternative equivalenti: bici o scialpinismo
Stato: ✅ importata (workout_id 1751921521, automatico il 04/11/2026)

Settimana: 2026-11-02
Sessione: S10-lungo-bici
Blocco: Base
Tipo: bici
Durata: 135 min
FC target: < 147 bpm
Note: LUNGO (versione bici) · ~800m D+ · Z2 FC<147 · 1,3× il tempo del trail (niente impatto) · CHO ogni 40 min
Stato: ✅ importata (workout_id 1751921526, automatico il 04/11/2026)

Settimana: 2026-11-02
Sessione: S10-lungo-skimo
Blocco: Base
Tipo: hiking
Durata: 105 min
FC target: < 147 bpm
Note: LUNGO (versione scialpinismo) · ~1350m D+ · FC<147 (ultimi 20 min fino all'AeT) · stesso tempo del trail · solo se c'è neve
Stato: ✅ importata (workout_id 1751921527, automatico il 04/11/2026)


### BLOCCO: Base — Settimana 11 (9–15 nov 2026) · 44 km · Tipo: B
> 3ª settimana di carico · nessuna gara · ultimo lungo (24 km) prima dello Shamano: prova di nutrizione a 40-50 g CHO/ora · sessioni senza giorno: scegli tu quando farle

Settimana: 2026-11-09
Sessione: S11-hill-sprints
Blocco: Base
Tipo: corsa qualità
Riscaldamento: 15 min FC < 141 bpm
Ripetute: 8x15sec recupero 3min
Defaticamento: 10 min FC < 141 bpm
Note: Hill Sprints #5 — sforzo MASSIMO · stop se non raggiungi più la distanza delle prime ripetute
Stato: ✅ importata (workout_id 1753166543, automatico il 06/11/2026)

Settimana: 2026-11-09
Sessione: S11-me
Blocco: Base
Tipo: forza
Durata: 55 min
Note: ME Workout #5 su SCALA INFINITA in palestra — 10 min riscaldamento lento + 25 min continui con zaino 7 kg (gradini alternati, senza appoggiarti ai corrimano) + 10 min defaticamento lento · FC 130-150 (oltre 155 rallenta) · le gambe devono bruciare, il cuore no · Core #2 dopo
Stato: ✅ importata (workout_id 1753166544, automatico il 06/11/2026)

Settimana: 2026-11-09
Sessione: S11-palestra
Blocco: Base
Tipo: forza
Durata: 60 min
Note: Palestra Giorno 1 — Adductor · Squat bilanciere · Hip Thrust · Leg Extension Mono · Calf · Push Down · ABS + Core #1
Stato: ✅ importata (workout_id 1753166547, automatico il 06/11/2026)

Settimana: 2026-11-09
Sessione: S11-easy-1
Blocco: Base
Tipo: corsa easy
Distanza: 6 km
FC target: < 141 bpm
Note: Easy Z1 · 3×150m DH pick-up alla fine
Stato: ✅ importata (workout_id 1753166549, automatico il 06/11/2026)

Settimana: 2026-11-09
Sessione: S11-lungo-corsa
Blocco: Base
Tipo: long trail
Distanza: 24 km
FC target: < 141 bpm (Z1) · ultimi 20 min Z2
Note: LUNGO (versione corsa) · ~1000m D+ · bastoncini + vest · CHO 40-50g/ora (1 gel ogni 40 min + barretta: prova per lo Shamano) · se puoi su sentiero tecnico · alternative equivalenti: bici o scialpinismo
Stato: ✅ importata (workout_id 1753166553, automatico il 06/11/2026)

Settimana: 2026-11-09
Sessione: S11-lungo-bici
Blocco: Base
Tipo: bici
Durata: 275 min
FC target: < 147 bpm
Note: LUNGO (versione bici) · ~1600m D+ · Z2 FC<147 · 1,3× il tempo del trail (niente impatto) · CHO ogni 40 min
Stato: ✅ importata (workout_id 1753166559, automatico il 06/11/2026)

Settimana: 2026-11-09
Sessione: S11-lungo-skimo
Blocco: Base
Tipo: hiking
Durata: 210 min
FC target: < 147 bpm
Note: LUNGO (versione scialpinismo) · ~2800m D+ · FC<147 (ultimi 20 min fino all'AeT) · stesso tempo del trail · solo se c'è neve
Stato: ✅ importata (workout_id 1753166565, automatico il 06/11/2026)


### BLOCCO: Base — Settimana 12 (16–22 nov 2026) · 48 km · Tipo: G (Trail dello Shamano 45K)
> Trail dello Shamano 45K · 1800m D+ · sentiero tecnico · domenica 22/11 (la gara è il lungo, senza workout Garmin) · B-race leggera: niente Hill Sprints né ME · solo easy nei 3 giorni prima della gara

Settimana: 2026-11-16
Sessione: S12-palestra
Blocco: Base
Tipo: forza
Durata: 60 min
Note: Palestra Giorno 2 — Lat Machine · Pulley · Trazioni EPS · Chest Press · Shoulder Press · Alzate laterali · ABS + Core #1 · palestra pre-gara: niente gambe pesanti
Stato: ✅ importata (workout_id 1760487769, automatico il 13/11/2026)

Settimana: 2026-11-16
Sessione: S12-easy-1
Blocco: Base
Tipo: corsa easy
Distanza: 3 km
FC target: < 141 bpm
Note: Easy Z1 · scioltezza pre-gara, nei giorni prima della gara
Stato: ✅ importata (workout_id 1760487772, automatico il 13/11/2026)


### BLOCCO: Base — Settimana 17 (21–27 dic 2026) · 17 km · Tipo: R (RIPARTENZA)
> Ripartenza dopo ~6 settimane senza correre (dal 9/11 solo ~4 km): corsa facile e breve, niente Hill Sprints né ME, DH pick-up sospesi · sessioni senza giorno: scegli tu quando farle

Settimana: 2026-12-21
Sessione: S17-palestra
Blocco: Base
Tipo: forza
Durata: 40 min
Note: Scheda A ridotta (scarico): Pendulum squat 2×6 + Step-up 2×6/gamba, carichi −30%
Stato: ✅ importata (workout_id 1800955291, automatico il 21/12/2026)

Settimana: 2026-12-21
Sessione: S17-easy-1
Blocco: Base
Tipo: corsa easy
Distanza: 5 km
FC target: < 135 bpm
Note: Ripartenza: passo molto facile, alterna corsa e cammino se serve · niente DH pick-up
Stato: ✅ importata (workout_id 1800955294, automatico il 21/12/2026)

Settimana: 2026-12-21
Sessione: S17-easy-2
Blocco: Base
Tipo: corsa easy
Distanza: 4 km
FC target: < 135 bpm
Note: Ripartenza: passo molto facile · niente DH pick-up
Stato: ✅ importata (workout_id 1800955297, automatico il 21/12/2026)

Settimana: 2026-12-21
Sessione: S17-lungo-corsa
Blocco: Base
Tipo: long trail
Distanza: 8 km
FC target: < 135 bpm
Note: LUNGO (versione corsa) · ~300m D+ · FC<135 · cammina le salite · corsa continua max 8 km (ITB) · alternative equivalenti: bici o scialpinismo
Stato: ✅ importata (workout_id 1800955299, automatico il 21/12/2026)

Settimana: 2026-12-21
Sessione: S17-lungo-bici
Blocco: Base
Tipo: bici
Durata: 90 min
FC target: < 140 bpm
Note: LUNGO (versione bici) · ~500m D+ · Z2 · 1,3× il tempo del trail (niente impatto)
Stato: ✅ importata (workout_id 1800955303, automatico il 21/12/2026)

Settimana: 2026-12-21
Sessione: S17-lungo-skimo
Blocco: Base
Tipo: hiking
Durata: 70 min
FC target: < 140 bpm
Note: LUNGO (versione scialpinismo) · ~900m D+ · stesso tempo del trail · solo se c'è neve
Stato: ✅ importata (workout_id 1800955307, automatico il 21/12/2026)


### BLOCCO: Base — Settimana 18 (28 dic–3 gen 2027) · 24 km · Tipo: B (RIPARTENZA)
> 2ª settimana di ripartenza: stessi principi, un po' di volume e le prime Hill Sprints a dose ridotta · sessioni senza giorno: scegli tu quando farle

Settimana: 2026-12-28
Sessione: S18-hill-sprints
Blocco: Base
Tipo: corsa qualità
Riscaldamento: 15 min FC < 141 bpm
Ripetute: 5x8sec recupero 3min
Defaticamento: 10 min FC < 141 bpm
Note: Hill Sprints (ripresa) — dose ridotta dopo la pausa: 5 ripetute da 8 sec, sforzo massimo ma senza forzare; niente se senti la bandelletta
Stato: ✅ importata (workout_id 1811931740, manuale il 01/01/2027)

Settimana: 2026-12-28
Sessione: S18-me
Blocco: Base
Tipo: forza
Durata: 50 min
Note: ME Workout su SCALA INFINITA in palestra (ripresa) — 10 min riscaldamento lento + 20 min continui con zaino 5 kg (gradini alternati, senza appoggiarti ai corrimano) + 10 min defaticamento lento · FC 130-150 (oltre 155 rallenta) · core breve dopo (plank laterale, dead bug, Pallof press)
Stato: ✅ importata (workout_id 1811931742, manuale il 01/01/2027)

Settimana: 2026-12-28
Sessione: S18-palestra-a
Blocco: Base
Tipo: forza
Durata: 85 min
Note: Scheda A — gambe (~85 min): riscaldamento 10' (infinity stair 6' FC<125 senza zaino, mobilità, elastico) · Pendulum squat 3×6 · Stacco rumeno 3×6 · Affondi al multipower 3×6/gamba · Step-up 2×8/gamba (discesa 3") · Hip thrust 3×8 · Leg curl sdraiato 3×10 · Polpacci (calf in piedi + seduto, 3" su / 3" giù) · Abduttori e adduttori 2×12 · niente cedimento sulle gambe · carichi leggeri nei primi 2 giorni dopo la pausa
Stato: ✅ importata (workout_id 1811931744, manuale il 01/01/2027)

Settimana: 2026-12-28
Sessione: S18-palestra-b
Blocco: Base
Tipo: forza
Durata: 95 min
Note: Scheda B — parte superiore e core (~95 min): riscaldamento 8' con band pull-apart · Trazioni 4×8-12 · Spinte in alto manubri 3×8 · Rematore 4×10-12 (presa neutra) · Panca inclinata 30° manubri 4×10-12 · Pec deck o croci ai cavi 3×12-15 · Alzate laterali 3×10 (+1 max) · Peck back 3×12-15 · Face pull 3×15 · Curl panca 60° 2×10 + hammer 2×10 · Push-down 2×12 · Core 15' (plank, bird-dog, plank laterale, Pallof press, dead bug, crunch al cavo)
Stato: ✅ importata (workout_id 1811931747, manuale il 01/01/2027)

Settimana: 2026-12-28
Sessione: S18-easy-1
Blocco: Base
Tipo: corsa easy
Distanza: 5 km
FC target: < 141 bpm
Note: Easy Z1 · niente DH pick-up fino a S19
Stato: ✅ importata (workout_id 1811931750, manuale il 01/01/2027)

Settimana: 2026-12-28
Sessione: S18-easy-2
Blocco: Base
Tipo: corsa easy
Distanza: 5 km
FC target: < 141 bpm
Note: Easy Z1
Stato: ✅ importata (workout_id 1811931753, manuale il 01/01/2027)

Settimana: 2026-12-28
Sessione: S18-hiking
Blocco: Base
Tipo: hiking
Durata: 60 min
FC target: < 130 bpm
Note: Recovery
Stato: ✅ importata (workout_id 1811931757, manuale il 01/01/2027)

Settimana: 2026-12-28
Sessione: S18-lungo-corsa
Blocco: Base
Tipo: long trail
Distanza: 9 km
FC target: < 141 bpm
Note: LUNGO (versione corsa) · ~350m D+ · FC<141 · cammina le salite · corsa continua max 8 km (ITB) · alternative equivalenti: bici o scialpinismo
Stato: ✅ importata (workout_id 1811931759, manuale il 01/01/2027)

Settimana: 2026-12-28
Sessione: S18-lungo-bici
Blocco: Base
Tipo: bici
Durata: 100 min
FC target: < 140 bpm
Note: LUNGO (versione bici) · ~600m D+ · Z2 · 1,3× il tempo del trail (niente impatto)
Stato: ✅ importata (workout_id 1811931762, manuale il 01/01/2027)

Settimana: 2026-12-28
Sessione: S18-lungo-skimo
Blocco: Base
Tipo: hiking
Durata: 80 min
FC target: < 140 bpm
Note: LUNGO (versione scialpinismo) · ~1050m D+ · stesso tempo del trail · solo se c'è neve
Stato: ✅ importata (workout_id 1811931763, manuale il 01/01/2027)


### BLOCCO: Base — Settimana 19 (4–10 gen 2027) · 27 km · Tipo: B
> 3ª settimana di ripartenza. Al buio la salita si fa in palestra: SCALA INFINITA 2 volte (dislivello Z2 + ME). Il lungo nel weekend, di giorno · sessioni senza giorno: scegli tu quando farle

Settimana: 2027-01-04
Sessione: S19-scala-z2
Blocco: Base
Tipo: forza
Durata: 55 min
Note: SCALA INFINITA · dislivello Z2 (al posto della corsa al buio) — 10 min riscaldamento lento + 40 min continui a FC 130-146 (sotto l'AeT 147), passo costante, zaino leggero o niente, senza appoggiarti ai corrimano + 5 min defaticamento · obiettivo ~450 m D+ · core breve dopo
Stato: ✅ importata (workout_id 1801004993, manuale il 21/12/2026)

Settimana: 2027-01-04
Sessione: S19-me
Blocco: Base
Tipo: forza
Durata: 55 min
Note: ME Workout su SCALA INFINITA in palestra — 25 min continui con zaino 7 kg (gradini alternati, senza appoggiarti ai corrimano) + 10 min defaticamento lento · FC 130-150 (oltre 155 rallenta) · core breve dopo (plank laterale, dead bug, Pallof press)
Stato: ✅ importata (workout_id 1801005000, manuale il 21/12/2026)

Settimana: 2027-01-04
Sessione: S19-palestra-a
Blocco: Base
Tipo: forza
Durata: 85 min
Note: Scheda A — gambe (~85 min): riscaldamento 10' (infinity stair 6' FC<125 senza zaino, mobilità, elastico) · Pendulum squat 3×6 · Stacco rumeno 3×6 · Affondi al multipower 3×6/gamba · Step-up 2×8/gamba (discesa 3") · Hip thrust 3×8 · Leg curl sdraiato 3×10 · Polpacci (calf in piedi + seduto, 3" su / 3" giù) · Abduttori e adduttori 2×12 · niente cedimento sulle gambe · la Scheda A non va il giorno prima del lungo
Stato: ✅ importata (workout_id 1801005006, manuale il 21/12/2026)

Settimana: 2027-01-04
Sessione: S19-palestra-b-corta
Blocco: Base
Tipo: forza
Durata: 60 min
Note: Scheda B corta (~60 min): riscaldamento 8' con band pull-apart · Trazioni 3×8-12 · Spinte in alto 3×8 · Rematore 3×10-12 · Panca inclinata 30° 3×10-12 · Alzate laterali 3×10 · Peck back 2×12-15 · Face pull 2×15 · Curl 2×10 · Core 10' — palestra pre-gara: niente gambe
Stato: ✅ importata (workout_id 1801005011, manuale il 21/12/2026)

Settimana: 2027-01-04
Sessione: S19-hill-sprints
Blocco: Base
Tipo: corsa qualità
Riscaldamento: 15 min FC < 141 bpm
Ripetute: 6x8sec recupero 3min
Defaticamento: 10 min FC < 141 bpm
Note: Hill Sprints — salita all'aperto di giorno OPPURE scala infinita a ritmo massimo (in alternativa tapis 12-15%): 6 ripetute da 8 sec, sforzo massimo; niente se senti la bandelletta
Stato: ✅ importata (workout_id 1801005015, manuale il 21/12/2026)

Settimana: 2027-01-04
Sessione: S19-easy-1
Blocco: Base
Tipo: corsa easy
Distanza: 5 km
FC target: < 141 bpm
Note: Easy Z1 · tapis o all'aperto di giorno · 3×150m DH pick-up alla fine (solo all'aperto)
Stato: ✅ importata (workout_id 1801005019, manuale il 21/12/2026)

Settimana: 2027-01-04
Sessione: S19-easy-2
Blocco: Base
Tipo: corsa easy
Distanza: 6 km
FC target: < 141 bpm
Note: Easy Z1 · tapis o all'aperto di giorno
Stato: ✅ importata (workout_id 1801005025, manuale il 21/12/2026)

Settimana: 2027-01-04
Sessione: S19-lungo-corsa
Blocco: Base
Tipo: long trail
Distanza: 10 km
FC target: < 141 bpm (Z1) · ultimi 20 min Z2
Note: LUNGO (versione corsa) · ~400m D+ · FC<141 · cammina le salite · corsa continua max 8 km (ITB) · bastoncini + vest · di giorno · alternative equivalenti: bici o scialpinismo
Stato: ✅ importata (workout_id 1801005034, manuale il 21/12/2026)

Settimana: 2027-01-04
Sessione: S19-lungo-bici
Blocco: Base
Tipo: bici
Durata: 115 min
FC target: < 140 bpm
Note: LUNGO (versione bici) · ~650m D+ · Z2 · 1,3× il tempo del trail (niente impatto)
Stato: ✅ importata (workout_id 1801005036, manuale il 21/12/2026)

Settimana: 2027-01-04
Sessione: S19-lungo-skimo
Blocco: Base
Tipo: hiking
Durata: 85 min
FC target: < 140 bpm
Note: LUNGO (versione scialpinismo) · ~1150m D+ · stesso tempo del trail · solo se c'è neve
Stato: ✅ importata (workout_id 1801005041, manuale il 21/12/2026)

### BLOCCO: Base — Settimana 20 (11–17 gen 2027) · 30 km · Tipo: B
> Ultima settimana piena prima dello scarico: scala infinita 45 min + ME, lungo di giorno nel weekend · sessioni senza giorno

Settimana: 2027-01-11
Sessione: S20-scala-z2
Blocco: Base
Tipo: forza
Durata: 60 min
Note: SCALA INFINITA · dislivello Z2 (al posto della corsa al buio) — 10 min riscaldamento lento + 45 min continui a FC 130-146 (sotto l'AeT 147), passo costante, zaino leggero o niente, senza appoggiarti ai corrimano + 5 min defaticamento · obiettivo ~500 m D+ · core breve dopo
Stato: ✅ importata (workout_id 1801030991, manuale il 21/12/2026)

Settimana: 2027-01-11
Sessione: S20-me
Blocco: Base
Tipo: forza
Durata: 55 min
Note: ME Workout su SCALA INFINITA in palestra — 25 min continui con zaino 7 kg (gradini alternati, senza appoggiarti ai corrimano) + 10 min defaticamento lento · FC 130-150 (oltre 155 rallenta) · core breve dopo (plank laterale, dead bug, Pallof press)
Stato: ✅ importata (workout_id 1801030995, manuale il 21/12/2026)

Settimana: 2027-01-11
Sessione: S20-palestra-a
Blocco: Base
Tipo: forza
Durata: 85 min
Note: Scheda A — gambe (~85 min): riscaldamento 10' (infinity stair 6' FC<125 senza zaino, mobilità, elastico) · Pendulum squat 3×6 · Stacco rumeno 3×6 · Affondi al multipower 3×6/gamba · Step-up 2×8/gamba (discesa 3") · Hip thrust 3×8 · Leg curl sdraiato 3×10 · Polpacci (calf in piedi + seduto, 3" su / 3" giù) · Abduttori e adduttori 2×12 · niente cedimento sulle gambe · la Scheda A non va il giorno prima del lungo
Stato: ✅ importata (workout_id 1801030999, manuale il 21/12/2026)

Settimana: 2027-01-11
Sessione: S20-palestra-b-corta
Blocco: Base
Tipo: forza
Durata: 60 min
Note: Scheda B corta (~60 min): riscaldamento 8' con band pull-apart · Trazioni 3×8-12 · Spinte in alto 3×8 · Rematore 3×10-12 · Panca inclinata 30° 3×10-12 · Alzate laterali 3×10 · Peck back 2×12-15 · Face pull 2×15 · Curl 2×10 · Core 10' — palestra pre-gara: niente gambe
Stato: ✅ importata (workout_id 1801031002, manuale il 21/12/2026)

Settimana: 2027-01-11
Sessione: S20-hill-sprints
Blocco: Base
Tipo: corsa qualità
Riscaldamento: 15 min FC < 141 bpm
Ripetute: 6x10sec recupero 3min
Defaticamento: 10 min FC < 141 bpm
Note: Hill Sprints — salita all'aperto di giorno OPPURE scala infinita a ritmo massimo (in alternativa tapis 12-15%): 6 ripetute da 10 sec, sforzo massimo; niente se senti la bandelletta
Stato: ✅ importata (workout_id 1801031005, manuale il 21/12/2026)

Settimana: 2027-01-11
Sessione: S20-easy-1
Blocco: Base
Tipo: corsa easy
Distanza: 6 km
FC target: < 141 bpm
Note: Easy Z1 · tapis o all'aperto di giorno · 3×150m DH pick-up alla fine (solo all'aperto)
Stato: ✅ importata (workout_id 1801031007, manuale il 21/12/2026)

Settimana: 2027-01-11
Sessione: S20-easy-2
Blocco: Base
Tipo: corsa easy
Distanza: 7 km
FC target: < 141 bpm
Note: Easy Z1 · tapis o all'aperto di giorno
Stato: ✅ importata (workout_id 1801031009, manuale il 21/12/2026)

Settimana: 2027-01-11
Sessione: S20-lungo-corsa
Blocco: Base
Tipo: long trail
Distanza: 11 km
FC target: < 141 bpm (Z1) · ultimi 20 min Z2
Note: LUNGO (versione corsa) · ~450m D+ · FC<141 · cammina le salite · bastoncini + vest · di giorno · alternative equivalenti: bici o scialpinismo
Stato: ✅ importata (workout_id 1801031010, manuale il 21/12/2026)

Settimana: 2027-01-11
Sessione: S20-lungo-bici
Blocco: Base
Tipo: bici
Durata: 125 min
FC target: < 140 bpm
Note: LUNGO (versione bici) · ~750m D+ · Z2 · 1,3× il tempo del trail (niente impatto)
Stato: ✅ importata (workout_id 1801031020, manuale il 21/12/2026)

Settimana: 2027-01-11
Sessione: S20-lungo-skimo
Blocco: Base
Tipo: hiking
Durata: 95 min
FC target: < 140 bpm
Note: LUNGO (versione scialpinismo) · ~1300m D+ · stesso tempo del trail · solo se c'è neve
Stato: ✅ importata (workout_id 1801031025, manuale il 21/12/2026)

### BLOCCO: Base — Settimana 21 (18–24 gen 2027) · 18 km · Tipo: R
> Scarico: metà Hill Sprints, palestra ridotta, niente ME · sessioni senza giorno

Settimana: 2027-01-18
Sessione: S21-scala-z2
Blocco: Base
Tipo: forza
Durata: 45 min
Note: SCALA INFINITA · dislivello Z2 (al posto della corsa al buio) — 10 min riscaldamento lento + 30 min continui a FC 130-146 (sotto l'AeT 147), passo costante, zaino leggero o niente, senza appoggiarti ai corrimano + 5 min defaticamento · obiettivo ~300 m D+ · core breve dopo
Stato: ✅ importata (workout_id 1801102380, manuale il 21/12/2026)

Settimana: 2027-01-18
Sessione: S21-palestra-a-ridotta
Blocco: Base
Tipo: forza
Durata: 60 min
Note: Scheda A corta (~60 min): riscaldamento · Pendulum squat 3×6 · Stacco rumeno 3×6 · Affondi al multipower 3×6/gamba · Polpacci · Abduttori e adduttori · discesa lenta 3", niente cedimento — SETTIMANA DI SCARICO: stessa A corta con carichi −30%
Stato: ✅ importata (workout_id 1801102385, manuale il 21/12/2026)

Settimana: 2027-01-18
Sessione: S21-hill-sprints
Blocco: Base
Tipo: corsa qualità
Riscaldamento: 15 min FC < 141 bpm
Ripetute: 3x8sec recupero 3min
Defaticamento: 10 min FC < 141 bpm
Note: Hill Sprints — salita all'aperto di giorno OPPURE scala infinita a ritmo massimo (in alternativa tapis 12-15%): 3 ripetute da 8 sec, sforzo massimo · metà dose (scarico); niente se senti la bandelletta
Stato: ✅ importata (workout_id 1801102389, manuale il 21/12/2026)

Settimana: 2027-01-18
Sessione: S21-easy-1
Blocco: Base
Tipo: corsa easy
Distanza: 6 km
FC target: < 141 bpm
Note: Easy Z1 · tapis o all'aperto di giorno
Stato: ✅ importata (workout_id 1801102392, manuale il 21/12/2026)

Settimana: 2027-01-18
Sessione: S21-lungo-corsa
Blocco: Base
Tipo: long trail
Distanza: 8 km
FC target: < 135 bpm
Note: LUNGO (versione corsa) · ~300m D+ · FC<135 · scarico · alternative equivalenti: bici o scialpinismo
Stato: ✅ importata (workout_id 1801102395, manuale il 21/12/2026)

Settimana: 2027-01-18
Sessione: S21-lungo-bici
Blocco: Base
Tipo: bici
Durata: 90 min
FC target: < 140 bpm
Note: LUNGO (versione bici) · ~500m D+ · Z2 · 1,3× il tempo del trail (niente impatto)
Stato: ✅ importata (workout_id 1801102400, manuale il 21/12/2026)

Settimana: 2027-01-18
Sessione: S21-lungo-skimo
Blocco: Base
Tipo: hiking
Durata: 70 min
FC target: < 140 bpm
Note: LUNGO (versione scialpinismo) · ~900m D+ · stesso tempo del trail · solo se c'è neve
Stato: ✅ importata (workout_id 1801102402, manuale il 21/12/2026)

### BLOCCO: Specifico — Settimana 22 (25–31 gen 2027) · 32 km · Tipo: S
> Specifico inizia — back-to-back vero: lungo 1 + lungo 2 in giorni consecutivi, di giorno nel weekend. Le ripetute al buio diventano scala infinita Z3-4 · sessioni senza giorno

Settimana: 2027-01-25
Sessione: S22-scala-z34
Blocco: Specifico
Tipo: forza
Durata: 48 min
Note: SCALA INFINITA · qualità Z3-4 (al posto delle ripetute di corsa al buio) — 10 min riscaldamento + 5×4 min a FC 153-158 (Z3 alta, senza superare l'AnT 159) con 2 min di recupero lento + 8 min defaticamento
Stato: da importare

Settimana: 2027-01-25
Sessione: S22-me
Blocco: Specifico
Tipo: forza
Durata: 50 min
Note: ME Workout su SCALA INFINITA in palestra — 30 min continui con zaino 8 kg (gradini alternati, senza appoggiarti ai corrimano) + 10 min defaticamento lento · FC 130-150 (oltre 155 rallenta) · subito dopo la palestra (stessa uscita, salta il riscaldamento)
Stato: da importare

Settimana: 2027-01-25
Sessione: S22-palestra-a-corta
Blocco: Specifico
Tipo: forza
Durata: 60 min
Note: Scheda A corta (~60 min): riscaldamento 10' · Pendulum squat 3×6 · Stacco rumeno 3×6 · Affondi al multipower 3×6/gamba · Polpacci · Abduttori e adduttori 2×12 · niente cedimento sulle gambe · non il giorno prima del lungo
Stato: da importare

Settimana: 2027-01-25
Sessione: S22-hill-sprints
Blocco: Specifico
Tipo: corsa qualità
Riscaldamento: 15 min FC < 141 bpm
Ripetute: 7x10sec recupero 3min
Defaticamento: 10 min FC < 141 bpm
Note: Hill Sprints — salita all'aperto di giorno OPPURE scala infinita a ritmo massimo (in alternativa tapis 12-15%): 7 ripetute da 10 sec, sforzo massimo; niente se senti la bandelletta
Stato: da importare

Settimana: 2027-01-25
Sessione: S22-easy-1
Blocco: Specifico
Tipo: corsa easy
Distanza: 8 km
FC target: < 141 bpm
Note: Easy Z1 · tapis o all'aperto di giorno
Stato: da importare

Settimana: 2027-01-25
Sessione: S22-lungo1-corsa
Blocco: Specifico
Tipo: long trail
Distanza: 12 km
FC target: < 141 bpm (Z1) · ultimi 20 min Z2
Note: LUNGO (versione corsa) · ~500m D+ · back-to-back giorno 1 · CHO 40-50 g/ora · bastoncini + vest · di giorno · alternative equivalenti: bici o scialpinismo
Stato: da importare

Settimana: 2027-01-25
Sessione: S22-lungo1-bici
Blocco: Specifico
Tipo: bici
Durata: 135 min
FC target: < 140 bpm
Note: LUNGO (versione bici) · ~800m D+ · Z2 · 1,3× il tempo del trail (niente impatto)
Stato: da importare

Settimana: 2027-01-25
Sessione: S22-lungo1-skimo
Blocco: Specifico
Tipo: hiking
Durata: 105 min
FC target: < 140 bpm
Note: LUNGO (versione scialpinismo) · ~1400m D+ · stesso tempo del trail · solo se c'è neve
Stato: da importare

Settimana: 2027-01-25
Sessione: S22-lungo2-corsa
Blocco: Specifico
Tipo: long trail
Distanza: 6 km
FC target: < 141 bpm
Note: LUNGO (versione corsa) · ~200m D+ · back-to-back giorno 2: il giorno dopo il lungo 1, a gambe stanche · FC<AeT · alternative equivalenti: bici o scialpinismo
Stato: da importare

Settimana: 2027-01-25
Sessione: S22-lungo2-bici
Blocco: Specifico
Tipo: bici
Durata: 65 min
FC target: < 140 bpm
Note: LUNGO (versione bici) · ~400m D+ · Z2 · 1,3× il tempo del trail (niente impatto)
Stato: da importare

Settimana: 2027-01-25
Sessione: S22-lungo2-skimo
Blocco: Specifico
Tipo: hiking
Durata: 50 min
FC target: < 140 bpm
Note: LUNGO (versione scialpinismo) · ~650m D+ · stesso tempo del trail · solo se c'è neve
Stato: da importare