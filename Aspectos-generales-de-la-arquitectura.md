A continuación se detallan los aspectos generales de la arquitectura

* [General](#general)
* [Modelo de datos](#modelo-de-datos)
* [Excepciones](#excepciones)
* [Paginación](#paginación)
* [Capa servicio](#capa-servicio)

## General
* Todo proyecto maven debe tener un **90%** de cobertura para que compile

## Modelo de datos
* Toda tabla de base de datos tiene como clave primaria un bigint autoincremental
* Toda entidad debe extender de la clase BaseEntity o BaseEntityWithAudit

## Excepciones
* Existe un AbelDevelopExceptionHandler que hereda del ResponseEntityExceptionHandler de Spring
* Dentro de los paquetes `com.abeldevelop.architecture.library.common.exception.client` y `com.abeldevelop.architecture.library.common.exception.server` están todas las dependencias que deben utilizarse, las cuales ya tiene el Http Code para devolverlo en la response
* No debe haber ningun try catch en código, la arquitectura gestiona las excepciones
* Si ha excepciones checked (es decir las que obligar capturar o poner throw en el método, deben convertirse a una de las excepciones existentes en los paquetes indicados anteriormente o una crear una nueva (que hereden de una excepción de las indicadas)
* Si se desean crear nuevas excepciones deben heredar de las excepciones existentes en los paquetes anteriores
* Si se desea crear un exception handler debe heredar de AbelDevelopExceptionHandler y solo capturar las excepciones nuevas creadas.

## Paginación
* En las búsquedas con paginación, la primera pagina debe ser 1
* Para hablar con la capa de servicio se debe utilizar en la entrada el objeto PaginationAndSortIn
* Para hablar con la capa de servicio se debe utilizar en la salida el objeto PaginationResult
* El recurso de paginación devuelto en la capa controladora debe ser PaginationResponseResource

## Capa servicio
* Todo servicio debe heredar de CommonService ya que dispone de utilidades comunes