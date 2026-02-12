# Comandos de Instalación y Configuración - Spring Project

Este documento contiene el historial de comandos ejecutados para configurar el entorno de Java y generar el proyecto base.

## 1. Instalación del Entorno (JDK)
Se instaló Java 21 utilizando Homebrew para macOS:

```bash
# Instalación del OpenJDK versión 21
brew install openjdk@21

# Creación del enlace simbólico para que el sistema reconozca Java (requiere sudo)
sudo ln -sfn /opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-21.jdk
```

## 2. Verificación de la versión
Confirmación de que la instalación fue exitosa:
```bash
java -version
```

## 3. Creación del Proyecto (Spring Boot 3.5.0)
Generación de la estructura del proyecto descargando la configuración desde **Spring Initializr**:

```bash
# Crear la carpeta del backend/spring
mkdir -p backend/spring

# Descargar y extraer el proyecto base
curl -G -L https://start.spring.io/starter.zip \
-d dependencies=web,data-jpa,h2,lombok \
-d javaVersion=21 \
-d type=maven-project \
-d name=spring-api \
-d artifactId=spring-api \
-d groupId=com.example \
-d bootVersion=3.5.0 \
-o backend/spring.zip && unzip backend/spring.zip -d backend/spring/ && rm backend/spring.zip
```

## 4. Comandos Útiles de Ejecución
Dentro de la carpeta `backend/spring`, puedes usar los siguientes comandos:

```bash
# Dar permisos de ejecución al wrapper de Maven
chmod +x mvnw

# Iniciar la aplicación en modo desarrollo
./mvnw spring-boot:run

# Limpiar y compilar el proyecto
./mvnw clean install
```

---
**Nota:** Este proyecto utiliza **Spring Boot** por defecto para facilitar la configuración y despliegue.
