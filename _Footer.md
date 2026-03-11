# Branch Strategy – Workflow Operativo

## 🔥 Obiettivi
- Dare un workflow chiaro per il team di sviluppo.
- Separare la parte pubblica (solo `main`) dal lavoro interno dell’organizzazione (`develop` + branch dedicati).
- Uniformare naming, PR e passaggio in produzione.

---

# 🚀 1. Visibilità del progetto
- Il repository è **pubblico**.
- Gli utenti esterni consultano e usano **solo il branch `main`**.
- Lo sviluppo avviene esclusivamente su:
  - `develop`
  - branch derivati da `develop`

---

# 🌱 2. Branch Principali

## main
- Codice stabile e pronto per la produzione.
- Utilizzato solo per release e passaggi ufficiali in produzione.
- Nessuna Pull Request diretta, salvo casi autorizzati.

## develop
- Branch principale di sviluppo.
- Contiene le funzionalità integrate dal team.
- Da questo branch derivano tutti i branch di lavoro.

---

# 👤 3. Branch di Sviluppo per Utente
Ogni sviluppatore lavora nel proprio branch personale, creato da `develop`.

**Naming convention:**
```
dev-<username>
```

**Esempio:**
```
dev-camillofierro
```

---

# 🧩 4. Branch per Singola Issue (Opzionale)

Se serve creare un branch specifico per un’attività/issue:

**Naming convention:**
```
dev-<username>-#issue
```

**Esempio:**
```
dev-camillofierro-8
```

---

# 🧪 5. Branch Temporanei di Test
Da utilizzare solo per test o prove rapide, **mai destinati a PR**.

**Naming convention:**
```
dev-<username>-temp
dev-<username>-#issue-temp
```

**Esempi:**
```
dev-camillofierro-temp
dev-camillofierro-8-temp
```

---

# 🔄 6. Processo di Sviluppo – Step Operativi

## Per ogni sviluppatore:
1. Crea o aggiorna il proprio branch da `develop`.
2. Lavora alla issue assegnata.
3. Verifica che **tutti gli Acceptance Criteria siano soddisfatti**.
4. Rimuovi porzioni di codice non necessarie alla PR (cleanup).
5. Effettua test locali.
6. Apri una **Pull Request verso `develop`**.

---

# 📥 7. Pull Request verso develop
Ogni PR deve:
- riferirsi a una specifica issue (se previsto)
- essere completa e pulita da codice temporaneo
- includere solo ciò che è necessario per la funzionalità
- rispettare gli Acceptance Criteria

---

# 🚢 8. Ruolo del main (Produzione)
Il branch `main` viene usato esclusivamente per:
- versioni stabili
- rilascio in produzione

Il passaggio `develop → main` avviene solo tramite **PR di release**, previa revisione e validazione.

---

# 📌 9. Schema Riassuntivo del Workflow
```
             +------------------------------+
             |            MAIN               |
             |     (Produzione Pubblica)     |
             +------------------------------+
                          ↑
                 Release PR (validata)
                          ↑
             +------------------------------+
             |           DEVELOP             |
             |  (Sviluppo dell’Organizzazione) |
             +------------------------------+
                ↑            ↑            ↑
  PR            |            |            |  PR
                |            |            |
   dev-user     dev-user-#issue      dev-user-temp
```

Il progetto è pubblico ma gli utenti esterni saranno invitati ad utilizzare solo il main, mentre gli appartenenti all'organizzazione lavoreranno in develop e i suoi branch;  
Ogni sviluppatore lavorerà all’interno di un branch dedicato, derivato da develop, seguendo la convenzione di naming dev-utente, dove utente è lo user di github (es.: dev-camillofierro);  
Una volta completata la propria issue, lo sviluppatore aprirà una Pull Request verso il branch develop;  
Se sarà necessario creare un branch per singola issue il naming sarà dev-utente-#issue (es.: dev-camillofierro-8);  
Le PR andranno fatte verso develop **solo dopo aver verificato il soddisfacimento degli Acceptance Criteria ed eliminato le parti non strettamente necessarie per la PR**, mentre il main si utilizzerà per il passaggio in produzione. Se si ha bisogno di una branch di test dovrà prendere il nome di dev-utente-temp (es.: dev-camillofierro-temp)o dev-utente-#issue-temp (es.: dev-camillofierro-8-temp);
