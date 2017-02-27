**Primary Actor**: Studente

**Stakeholders and Interests List:**
 - Professore: vuole poter creare un nuovo corso in modo da poter permettere agli studenti che seguono le sue lezioni di iscriversi
 - Studente: vuole poter iscriversi ad un corso che sta seguendo
 
**Preconditions:** Studenti e Professori sono autenticati nel sistema

**Main Success Scenario (Basic Flow) :**

1. Il professore inserisce le informazioni necessarie per la creazione di un nuovo corso
2. Il sistema valida le informazioni e le memorizza 
3. Lo studente seleziona il corso al quale vuole iscriversi
4. Il sistema registra l'iscrizione al corso e la rende visibile sia allo studente che al professore    

**Special Requirements:**
 * Non deve poter essere consentita la creazione di due corsi aventi lo stesso nome
 * Lo studente può iscriversi una sola volta ad un corso
 * Lo studente può iscriversi a corsi in base al Corso di Laurea che sta frequentando