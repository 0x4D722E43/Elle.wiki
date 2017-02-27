![Domain Model](https://github.com/claudio-unipv/Progetto-L/blob/master/docs/DomainBusinessModel.png)

### Domain Definitions

**FACOLTA’ (Faculty)**: è una delle unità che compongono l’università. Ciascuna prevede diversi Corsi di Laurea. Esempi sono facoltà di Ingegneria, Economia, Medicina etc…

**CORSO DI LAUREA (Degree Course)**: rappresenta un percorso di studi scelto dallo studente all’interno di una facoltà. E’ caratterizzato da una serie di Corsi che lo studente deve sostenere per il conseguimento finale del titolo. Esempi per la facoltà di Ingegneria sono i Corsi di Laurea in Ingegneria Industriale, Bioingegneria, Ingegneria Civile e Ambientale etc…

**CORSO (Course)**: è semplicemente un insegnamento universitario, tenuto da un docente. 

**ESAME (Exam)**: è una prova che lo studente deve sostenere per considerare superato il Corso che ha frequentato. All’interno del nostro dominio il termine Esame viene utilizzato come sinonimo di Appello d’Esame

Sia nella documentazione che nel codice si è cercato di mantenere un glossario consistente. Per esempio uno studente si _iscrive ad un corso_ (enrollOnCourse) e si _prenota ad esame_ (bookExam)