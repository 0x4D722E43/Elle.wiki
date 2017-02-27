**Primary Actor**: Studente

**Stakeholders and Interests List:**
 - Studente: vuole poter prenotarsi all'appello d'esame desiderato e ricevere la comunicazione della votazione d'esame in modo di poter eventualmente accettare o rifiutare il voto
 - Professore: vuole poter creare nuovi esami e notificare gli studenti delle votazioni ottenute in maniera automatica 

**Preconditions:** Studenti e Professori sono autenticati nel sistema

**Main Success Scenario (Basic Flow) :**

1. Il professore inserice le informazioni necessarie per la creazione di un nuovo esame
2. Il sistema le valida e le memorizza
3. Il professore apre le prenotazioni per l'esame
4. Il sistema rende visibile l'esame agli studenti che hanno la possibilità di prenotarsi
5. Lo studente sostiene l'esame a cui si è prenotato
6. Il docente corregge i compiti e fornisce al sistema le votazioni dei singoli studenti
7. Il sistema comunica l'esito agli studenti dando loro la possibilità di accettare o rifiutare il voto
8. Lo studente accetta il voto proposto
9. Il sistema registra l'esito e segnala che lo studente ha superato il corso    

**Alternate Flows:**

* Lo studente non si presenta o non supera l'esame: il corso risulta ancora da superare;
* Lo studente rifiuta il voto proposto: il corso risulta ancora da superare;

**Special Requirements:**
 * Agli studenti deve essere consentito iscriversi solo ad esami di corsi che non hanno ancora superato
 * Uno studente non può effettuare più di una prenotazione per esame    
