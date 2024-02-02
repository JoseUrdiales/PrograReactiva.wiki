# **PROGRAMACIÓN REACTIVA**
_**Estudiante:** José Luis Urdiales Cuenca._
## **INTRODUCCIÓN.**
La programación reactiva es un paradigma enfocado en el trabajo con flujos de datos finitos o infinitos de manera asíncrona.
  
Se puede utilizar en una variedad de aplicaciones y casos de uso, incluyendo aplicaciones web en tiempo real, sistemas de streaming de datos, interfaces de usuario interactivas, y más. Su concepción y evolución ha ido ligada a la publicación del [Manifiesto Reactivo](http://www.reactivemanifesto.org/).

***

## **MANIFIESTO REACTIVO.**

### **¿Que es?**

El Manifiesto Reactivo es un documento que establece los principios fundamentales y los valores centrales que guían el diseño de sistemas reactivos.

### **Principios de los sistemas reactivos:**

* **Responsivos:** El sistema responde a tiempo en la medida de lo posible, responsividad significa que los problemas pueden ser detectados rápidamente y tratados efectivamente.
* **Resilentes:** El sistema se mantiene en funcionamiento, incluso en caso de fallos en el hardware, software o en el entorno.
* **Elásticos:** El sistema se mantiene responsivo bajo variaciones en la carga de trabajo, ya sea incrementando o reduciendo los recursos asignados.
* **Orientados a mensajes:** Los Sistemas Reactivos confían en el intercambio de mensajes asíncrono para establecer fronteras entre componentes, lo que asegura bajo acoplamiento, aislamiento y transparencia de ubicación.  
Los mensajes asíncronos en la programación reactiva permiten una comunicación flexible, escalable y resiliente entre los componentes del sistema, lo que contribuye a sistemas más eficientes y robustos.

Si bien el Manifiesto Reactivo y los principios de la programación reactiva ofrecen numerosas ventajas en términos de resiliencia, escalabilidad y responsividad, también pueden presentar desafíos en términos de complejidad, curva de aprendizaje y requisitos de infraestructura.

***

## **PATRÓN OBSERVER.**

El patrón observer permite observar los cambios producidos por un objeto, de esta forma, cada cambio que afecte el estado del objeto observado lanzará una notificación a los observadores.

### **Roles principales del patrón observer.**
En el patrón Observer, hay tres roles principales:

* **Sujeto (Observable):** Es el objeto que es observado. Mantiene una lista de observadores y proporciona métodos para agregar, eliminar y notificar a los observadores cuando cambia su estado.
* **Observador:** Representa a los objetos que están interesados en el estado del sujeto. Define un método de actualización que es llamado por el sujeto cuando ocurre un cambio.
* **Observadores Concretos:** Son las clases que implementan la interfaz de Observador. Estas clases definen cómo reaccionarán ante los cambios de estado del sujeto.

***

## **FRAMEWORKS REACTIVOS**