**Operation**: _siIscriveACorso(corso)_
 
**Cross-References**: Use Case Gestisce Corso  

**Preconditions**: 
 * lo studente è autenticato nel sistema
 * lo studente deve avere a disposizione una lista di corsi tra cui scegliere per l'iscrizione
 * i corsi disponibili devono essere scelti in base al Corso di Laurea dello studente, escludendo quelli a cui lo studente è già iscritto  

**Postconditions**: 
 * l'iscrizione al corso è visibile allo studente 
 * l'iscrizione è visibile al professore che gestisce il corso

**Traduzione**: enrollOnCourse(course)