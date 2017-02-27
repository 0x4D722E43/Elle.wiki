![ServicesClass](https://github.com/claudio-unipv/Progetto-L/blob/master/docs/ServicesClass.png)

I services sono classi stateless che implementano la logica di business. Ciascun service utlizza come dependencies le Repositories, che gli vengono passate attraverso il costruttore. A loro volta sono utilizzati dai Controller dell'interfaccia grafica che ne ottengono un'istanza attraverso la classe ServiceInjection. 

All'interno del package Services le classi sono organizzate seguendo i casi d'uso.

### Gestisce Corso

![ManageCourseServices](https://github.com/claudio-unipv/Progetto-L/blob/master/docs/ManageCourseServices.png)

### Gestisce Esame

![ManageExamServices](https://github.com/claudio-unipv/Progetto-L/blob/master/docs/ManageExamServices.png)

### Registra Utente

![RegistrationService](https://github.com/claudio-unipv/Progetto-L/blob/master/docs/RegistrationServices.png)

### Servizi Account

![AccountServices](https://github.com/claudio-unipv/Progetto-L/blob/master/docs/AccountService.png)
