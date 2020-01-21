Esta Wiki tiene como objetivo explicar la arquitectura backend diseñada y como utilizarla

La arquitectura tendrá una única versión que sera la heredada del parent pom. Cuando se genera una nueva release de la arquitectura, aunque una librería o un starter no tenga cambios se generara una nueva release de la misma.

### Paginas de referencia
* [Instalación](https://github.com/abeldevelop/backend-architecture/wiki/Instalacion)
* [Parent Poms](https://github.com/abeldevelop/backend-architecture/wiki/Parent-Poms)
* [Arquetipos Maven](https://github.com/abeldevelop/backend-architecture/wiki/Arquetipos-Maven)
* [Librerías](https://github.com/abeldevelop/backend-architecture/wiki/Librerias)
* [Servidores](https://github.com/abeldevelop/backend-architecture/wiki/Servidores)
* [Servicios](https://github.com/abeldevelop/backend-architecture/wiki/Servicios)
* [Aplicaciones creadas](https://github.com/abeldevelop/backend-architecture/wiki/Aplicaciones-creadas)

### [Releases](https://github.com/abeldevelop/backend-architecture/wiki/Releases)
* [1.0.0-SNAPSHOT](https://github.com/abeldevelop/backend-architecture/wiki/Release-1.0.0)


### Aspectos generales de la arquitectura
#### General
* Todo proyecto maven debe tener un **90%** de cobertura para que compile

#### Modelo de datos
* Toda tabla de base de datos tiene como clave primaria un integer autoincremental
* Toda entidad debe extender de la clase BaseEntity, BaseEntityWithAudit o BaseEntityWithAuditAndVersion
