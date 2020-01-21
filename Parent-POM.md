El código fuente se encuentra en el siguiente [repositorio](https://github.com/abeldevelop/parent-pom)


Con el parent pom lo que conseguiremos es gestionar todas las versiones de las de las librerías utilizadas, así como la versión y configuración de los plugins.

# Tabla de contenidos
* **[Configuración de plugins utilizados](#configuración-de-plugins-utilizados)**
    * **[spring-boot-maven-plugin](#spring-boot-maven-plugin)**
* **[Versiones](#versiones)**
    * **[Versiones de librerías utilizadas](#versiones-de-librerías-utilizadas)**
    * **[Versiones de los plugins utilizados](#versiones-de-los-plugins-utilizados)**


## Configuración de plugins utilizados

### spring-boot-maven-plugin
Se ha añadido el execution **build-info** añadiendo la property **parentPomVersion** con el valor de **parent-pom.version** para que pueda ser consultada a través de **actuator** en el endpoint */actuator/info*

### jacoco-maven-plugin
Se ha configurado para que un proyecto maven no compile si no tiene un **90%** de cobertura.


## Versiones
### Versiones de librerías utilizadas

| groupId | artifactId | version |
| ------ | ------ | ------ |
| org.springframework.boot | spring-boot-starter-parent | 2.2.4.RELEASE |
| org.springframework.cloud | spring-cloud-dependencies | Hoxton.SR1 |
| org.projectlombok | lombok | 1.18.10 |

### Versiones de los plugins utilizados
| groupId | artifactId | version |
| ------ | ------ | ------ |
|org.springframework.boot|spring-boot-maven-plugin|2.2.4.RELEASE |
|org.jacoco|jacoco-maven-plugin|0.8.5|

