Para crear un nuevo servicio:

1. Seguir las instrucciones de instalación de la arquitectura indicadas [aquí](https://github.com/abeldevelop/backend-architecture/wiki/Instalacion)
1. En Eclipse
   1. File -> New -> Maven Project
   1. En la ventana que nos sale dar next
   1. En la siguiente ventana
      1. En catalog: Seleccionar: _Nexus Indexer_
      1. En la tabla de abajo seleccionar el arquetipo con el _groupId_: `com.abeldevelop.architecture` y _artifacId_: `service-archetype`
      1. Pulsamos en next
   1. En la siguiente ventana _(los valores en **negrita** reemplazar por los que correspondan)_
      1. groupId: com.abeldevelop.blog
      1. artifactId: **blog-category**
      1. version: **0.0.1-SNAPSHOT**
      1. package: com.abeldevelop.**blog.category**
      1. En properties añadir
         1. serverPort: **8001**
         1. projectName: **blog**
