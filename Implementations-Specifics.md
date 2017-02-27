Durante il design dell'applicazione si è cercato di renderla il più possibile framework indipendent; tuttavia nella fase di realizzazione del progetto è stato necessario fare delle scelte tra diverse tecnologie implementative.

* _Tomcat_ come Web Server. E' più "lightweight" rispetto ad Application Servers come Glasshfish o Wildfly e in particolare è sembrato eccessivo servirsi della tecnologia JavaEE considerando i requisiti del progetto.

* _JSF_ per lo sviluppo dell'interfaccia grafica Web. E' il framework più "moderno" per lo sviluppo di Web UI e supportato dalla libreria PrimeFaces permette di realizzare pagine web "rispettabili" senza un eccessivo costo di apprendimento. Con questa scelta di fatto i Controller delle pagine web sono implementati con ManagedBean di JSF.

* _Hibernate implementation of JPA_ come framework per la persistenza dei dati in un database MYSQL. Si è cercato tuttavia di rendere l'applicazione in meno possibile Hibernate dipendente con l'utilizzo del pattern Repository ed utilizzando un il file mapping.xml (contenuto nella cartella WEB-INF/classes/META-INF) per mappare le entità del dominio con le tables del database SQL (evitando le JPA annotations direttamente all'interno delle classi del dominio)   
     
Per semplificare l'inclusione di librerie esterne la Web Application è stata realizzata utilizzando Maven. 