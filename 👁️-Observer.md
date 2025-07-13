## 📚 Descripción del patrón
El patrón **Observer** permite que múltiples objetos (observadores) escuchen cambios en otro objeto (el sujeto observado) sin acoplamiento directo.

## 🧩 Enunciado del ejercicio
Se desea observar los cambios en el stock y precio de un producto.

**Pasos**:
* Define una interfaz `Observador` con:
    * `notificarStock(int stockAnterior, int stockActual)`
    * `notificarPrecio(float precioAnterior, float precioActual)`
    * `String getUltimaNotificacion()`

* Implementa los siguientes observadores:
    1. `AlertaStockCritico`: alerta si stock < 5.
    2. `LoggerDeCambios`: registra todos los cambios.
    3. `SeguimientoDeDescuentos`: detecta rebajas.
    4. `NotificadorDeClientes`: avisa si vuelve el stock o hay rebajas.
    5. `IndicadorDeReabastecimiento`: detecta reabastecimiento desde cero.

* Crea un `Producto` que soporte `agregarObservador()` y notifique a todos los observadores ante cambios.

## 🧪 Test

Las clases de test para validar el ejercicio las puedes descargar de [main/src/test/java/es/cresdev/patterns/observer/productos](https://github.com/EmilioCrespoPeran/pattern-designs/tree/main/src/test/java/es/cresdev/patterns/observer/productos)


