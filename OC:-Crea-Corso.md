**Operation**: _creaCorso(nome, crediti, CorsoDiLaurea)_
 
**Cross-References**: Use Case Gestisce Corso  

**Preconditions**: 
 * il professore è autenticato nel sistema
 * non deve esistere un corso avente lo stesso nome  di quello specificato dal professore
 * le informazioni fornite per il nuovo corso non devono essere nulle

**Postconditions**: 
 * il nuovo corso è visibile al professore che l'ha creato 
 * il nuovo corso è visibile agli studenti iscritti al corso di laurea per cui il corso è stato creato

**Traduzione**: createCourse(name, credits, DegreeCourse)