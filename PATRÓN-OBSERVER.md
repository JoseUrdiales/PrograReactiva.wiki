![utpl](https://github.com/JoseUrdiales/PrograReactiva/assets/49536509/2afdbb2b-6b3b-4c13-8a7f-b3530ea22e1f)

# **Roles principales del patrón observer.**
El patrón observer permite observar los cambios producidos por un objeto, de esta forma, cada cambio que afecte el estado del objeto observado lanzará una notificación a los observadores.

# **Roles principales del patrón observer.**
En el patrón Observer, hay tres roles principales:

* **Sujeto (Observable):** Es el objeto que es observado. Mantiene una lista de observadores y proporciona métodos para agregar, eliminar y notificar a los observadores cuando cambia su estado.
* **Observador:** Representa a los objetos que están interesados en el estado del sujeto. Define un método de actualización que es llamado por el sujeto cuando ocurre un cambio.
* **Observadores Concretos:** Son las clases que implementan la interfaz de Observador. Estas clases definen cómo reaccionarán ante los cambios de estado del sujeto.