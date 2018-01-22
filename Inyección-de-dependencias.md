Se crean todos los objetos al arrancar la aplicación, no en tiempo de ejecución y los mete dentro de su container. Para hacer uso de estos, solo llamamos a la inyección de dependencias. A estos objetos se les denomina beans.

Tipos de anotaciones:
- @Component <- Es el padre de todas.
- @Controller("identificador") <- es un component con funciones de la capa de presentación (iu).
- @Service("identificador") <- es un component con funciones de la capa de servicios (business).
- @Repository("identificador") <- es un component con funciones de la capa de acceso a datos (persistence).
***
Para aplicar inyección de dependencias:
- @Autowired <- Indica a Spring que el bean se encuentra dentro de su container.
- @Qualifier("identificador") <- devuelve el bean que queremos obtener.