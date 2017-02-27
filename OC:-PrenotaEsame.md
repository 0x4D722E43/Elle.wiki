**Operation**: _prenotaEsame(esame)_
 
**Cross-References**: Use Case Esame  

**Preconditions**: 
 * lo studente è autenticato nel sistema
 * lo studente deve avere a disposizione una lista di esami a cui si può prenotare
 * nella lista devono comparire gli esami dei corsi a cui è iscritto
 * nella lista **non** devono comparire gli esami dei corsi che ha già superato 
 * se uno studente ha già un prenotazione o un esito in sospeso per l'esame di un corso, **non** deve comparire nella lista nessun esame di quel corso

**Postconditions**: 
 * la prenotazione all'esame è visibile allo studente
 * la prenotazione all'esame è visibile al professore

**Traduzione nel codice**: bookExam(exam)