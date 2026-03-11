Il progetto è pubblico ma gli utenti esterni saranno invitati ad utilizzare solo il main, mentre gli appartenenti all'organizzazione lavoreranno in develop e i suoi branch;  
Ogni sviluppatore lavorerà all’interno di un branch dedicato, derivato da develop, seguendo la convenzione di naming dev-utente, dove utente è lo user di github (es.: dev-camillofierro);  
Una volta completata la propria issue, lo sviluppatore aprirà una Pull Request verso il branch develop;  
Se sarà necessario creare un branch per singola issue il naming sarà dev-utente-#issue (es.: dev-camillofierro-8);  
Le PR andranno fatte verso develop ### solo dopo aver verificato il soddisfacimento degli Acceptance Criteria ed eliminato le parti non strettamente necessarie per la PR, mentre il main si utilizzerà per il passaggio in produzione. Se si ha bisogno di una branch di test dovrà prendere il nome di dev-utente-temp (es.: dev-camillofierro-temp)o dev-utente-#issue-temp (es.: dev-camillofierro-8-temp);
