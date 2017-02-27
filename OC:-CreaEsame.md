**Operation**: _creaEsame(corso, data, aula, descrizione)_
 
**Cross-References**: Use Case Gestisce Esame  

**Preconditions**: 
 * il professore è autenticato nel sistema
 * le informazioni fornite per il nuovo esame non devono essere nulle

**Postconditions**: 
 * il nuovo esame è visibile al professore
 * il nuovo esame ha le prenotazioni chiuse, per cui non è visibile a nessuno studente

**Traduzione**: createExam(course, date, room, description)