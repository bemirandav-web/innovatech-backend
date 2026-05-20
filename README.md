# InnovaTech Backend

Repositorio monorepo que contiene los microservicios backend de **InnovaTech**, desarrollados con **Spring Boot 3.4** y **Java 17**.

---

## 📦 Microservicios

| Servicio | Directorio | Puerto por defecto | Descripción |
|----------|------------|-------------------|-------------|
| **Ventas** | `ventas-service/` | 8080 | API REST para gestión de ventas |
| **Despachos** | `despachos-service/` | 8081 | API REST para gestión de despachos |

---

## 🛠️ Tecnologías

- **Java 17**
- **Spring Boot 3.4.4**
- **Spring Data JPA** + **Hibernate**
- **MySQL 8** (conexión vía variables de entorno)
- **Lombok**
- **SpringDoc OpenAPI** (Swagger UI)
- **Maven**
- **Docker** (multi-stage build)

---

## ⚙️ Variables de Entorno

Ambos servicios requieren las siguientes variables para conectarse a la base de datos MySQL:

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `DB_ENDPOINT` | Host de la base de datos | `localhost` |
| `DB_PORT` | Puerto de MySQL | `3306` |
| `DB_NAME` | Nombre de la base de datos | `ventas_db` / `despachos_db` |
| `DB_USERNAME` | Usuario de la base de datos | `root` |
| `DB_PASSWORD` | Contraseña de la base de datos | `password` |

---

## 🚀 Ejecución Local (Maven)

### Requisitos previos
- Java 17+
- Maven 3.9+
- MySQL 8 corriendo localmente

### Ventas
```bash
cd ventas-service
export DB_ENDPOINT=localhost DB_PORT=3306 DB_NAME=ventas_db DB_USERNAME=root DB_PASSWORD=password
./mvnw spring-boot:run
```

### Despachos
```bash
cd despachos-service
export DB_ENDPOINT=localhost DB_PORT=3306 DB_NAME=despachos_db DB_USERNAME=root DB_PASSWORD=password
./mvnw spring-boot:run
```

---

## 🐳 Ejecución con Docker

### Construir imágenes

```bash
# Ventas
cd ventas-service
docker build -t innovatech-ventas .

# Despachos
cd ../despachos-service
docker build -t innovatech-despachos .
```

### Ejecutar contenedores

```bash
# Ventas (expuesto en puerto 8081)
docker run -d -p 8081:8080 --name ventas \
  -e DB_ENDPOINT=host.docker.internal \
  -e DB_PORT=3306 \
  -e DB_NAME=ventas_db \
  -e DB_USERNAME=root \
  -e DB_PASSWORD=password \
  innovatech-ventas

# Despachos (expuesto en puerto 8082)
docker run -d -p 8082:8080 --name despachos \
  -e DB_ENDPOINT=host.docker.internal \
  -e DB_PORT=3306 \
  -e DB_NAME=despachos_db \
  -e DB_USERNAME=root \
  -e DB_PASSWORD=password \
  innovatech-despachos
```

> **Nota:** En Linux, reemplaza `host.docker.internal` por la IP de tu host o usa `--network host`.

---

## 📖 Documentación API (Swagger UI)

Una vez levantados los servicios, accede a la documentación interactiva:

- **Ventas:** [http://localhost:8081/swagger-ui.html](http://localhost:8081/swagger-ui.html)
- **Despachos:** [http://localhost:8082/swagger-ui.html](http://localhost:8082/swagger-ui.html)

---

## 📁 Estructura del Proyecto

```
innovatech-backend/
├── ventas-service/          # Microservicio de Ventas
│   ├── Dockerfile
│   ├── pom.xml
│   ├── mvnw / mvnw.cmd
│   └── src/
│       ├── main/java/com/citt/
│       │   ├── controller/VentaController.java
│       │   ├── persistence/entity/Venta.java
│       │   ├── persistence/repository/VentaRepository.java
│       │   ├── persistence/services/VentaService.java
│       │   ├── config/OpenApiConfing.java
│       │   └── exceptions/
│       └── main/resources/application.properties
├── despachos-service/       # Microservicio de Despachos
│   ├── Dockerfile
│   ├── pom.xml
│   ├── mvnw / mvnw.cmd
│   └── src/
│       ├── main/java/com/citt/
│       │   ├── controller/DespachoController.java
│       │   ├── persistence/entity/Despacho.java
│       │   ├── persistence/repository/DespachoRepository.java
│       │   ├── persistence/services/DespachoService.java
│       │   ├── config/CorsConfig.java, OpenApiConfig.java
│       │   └── exceptions/
│       └── main/resources/application.properties
├── .gitignore
└── README.md
```

---

## 🛑 Detener y eliminar contenedores

```bash
docker stop ventas despachos
docker rm ventas despachos
docker rmi innovatech-ventas innovatech-despachos
```
