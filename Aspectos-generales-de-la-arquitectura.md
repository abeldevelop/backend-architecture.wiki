A continuación se detallan los aspectos generales de la arquitectura

## General
* Todo proyecto maven debe tener un **90%** de cobertura para que compile

## Modelo de datos
* Toda tabla de base de datos tiene como clave primaria un integer autoincremental
* Toda entidad debe extender de la clase BaseEntity, BaseEntityWithAudit o BaseEntityWithAuditAndVersion