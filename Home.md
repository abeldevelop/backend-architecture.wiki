Esta Wiki tiene como objetivo explicar la arquitectura backend diseñada y como utilizarla

La arquitectura tendrá una única versión que sera la heredada del parent pom. Cuando se genera una nueva release de la arquitectura, aunque una librería o un starter no tenga cambios se generara una nueva release de la misma.

### Paginas de referencia
* [Requisitos](https://github.com/abeldevelop/backend-architecture/wiki/Requisitos-para-la-arquitectura)
* [Instalación](https://github.com/abeldevelop/backend-architecture/wiki/Instalacion)
* [Aspectos generales de la Arquitectura](https://github.com/abeldevelop/backend-architecture/wiki/Aspectos-generales-de-la-arquitectura)
* [Parent Poms](https://github.com/abeldevelop/backend-architecture/wiki/Parent-Poms)
* [Arquetipos Maven](https://github.com/abeldevelop/backend-architecture/wiki/Arquetipos-Maven)
* [Librerías](https://github.com/abeldevelop/backend-architecture/wiki/Librerias)
* [Servidores](https://github.com/abeldevelop/backend-architecture/wiki/Servidores)
* [Servicios](https://github.com/abeldevelop/backend-architecture/wiki/Servicios)
* [Config Repository](https://github.com/abeldevelop/config-repository)
* [Aplicaciones creadas](https://github.com/abeldevelop/backend-architecture/wiki/Aplicaciones-creadas)

### [Releases](https://github.com/abeldevelop/backend-architecture/wiki/Releases)
* [1.0.0-SNAPSHOT](https://github.com/abeldevelop/backend-architecture/wiki/Release-1.0.0)

### Listado de puertos
#### Servidores

| servidor | puerto | repositorio |
| ------ | ------ | ------ |
| discovery-server | 8761 | [link](https://github.com/abeldevelop/discovery-server) |
| config-server | 8888 | [link](https://github.com/abeldevelop/config-server) |

#### Servicios de la arquitectura 

| servicio | puerto | repositorio |
| ------ | ------ | ------ |
| labels-and-errors-service | 8001 | [link](https://github.com/abeldevelop/labels-and-errors) |
| applications-service | 8002 | [link](https://github.com/abeldevelop/applications-service) |

#### Servicios de aplicaciones

| servicio | puerto | repositorio |
| ------ | ------ | ------ |
| pendiente | pendiente | pendiente |