# Hola, soy Milton Gómez 👋

**Desarrollador Backend Senior — Java · Spring Boot · Node.js · Angular**

Desarrollador backend y estudiante de Ingeniería de Sistemas y Computación en la Universidad del Quindío (Armenia, Colombia). Construyo APIs REST seguras y sistemas distribuidos con Spring Boot, desde el modelo de dominio hasta el despliegue con Docker y CI/CD.

- 🔭 Proyecto más reciente: **[Microservicios Bancarios](https://github.com/MiltonGomez775/microservicios-bancarios)**, un sistema de clientes, cuentas y movimientos con arquitectura limpia, Kafka y pruebas de integración con Testcontainers.
- 🌱 Ahora mismo: sigo profundizando en Java y me estoy enfocando en **Node.js**
- 💼 Abierto a nuevas oportunidades como desarrollador backend
- 📫 Contacto: [miltoncesargomez@hotmail.com](mailto:miltoncesargomez@hotmail.com) · [milton1rozo2@gmail.com](mailto:milton1rozo2@gmail.com) · [LinkedIn](https://www.linkedin.com/in/milton-cesar-gomez-rozo-a4576b24b)

---

### ⭐ Proyecto destacado: [Microservicios Bancarios](https://github.com/MiltonGomez775/microservicios-bancarios)

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4-6DB33F?logo=springboot&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?logo=apachekafka&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker%20Compose-2496ED?logo=docker&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-291A3F?logo=testcontainers&logoColor=white)
![CI](https://github.com/MiltonGomez775/microservicios-bancarios/actions/workflows/ci.yml/badge.svg)

Sistema bancario con dos microservicios en Java 21 y Spring Boot: **clientes-service** (personas, clientes y autenticación) y **cuentas-service** (cuentas, movimientos y estado de cuenta), cada uno con su propia base de datos y comunicados por eventos.

- 🏛️ **Arquitectura limpia** en cada servicio (dominio, aplicación e infraestructura), con la separación verificada por pruebas de **ArchUnit**.
- 📨 **Kafka con patrón Outbox**: el cambio y su evento se guardan en la misma transacción, con cola de errores (DLT), consumidor idempotente y usuarios SASL con permisos por servicio.
- 🔐 **JWT** emitido por clientes-service y validado por cuentas-service, con roles ADMIN y CLIENTE y aislamiento de datos entre clientes.
- 💰 **Reglas de negocio en el dominio**: saldo no disponible (422 con ProblemDetail), bloqueo de fila contra operaciones simultáneas y reporte de estado de cuenta sin consultas N+1.
- 🧪 **Pruebas** unitarias, de capa REST y de integración con **Testcontainers** (PostgreSQL + Kafka), con cobertura en **JaCoCo**.
- 🐳 Se levanta completo con `docker compose up`, y **GitHub Actions** compila y prueba en cada push y pull request.

---

### 🛠️ Tecnologías

**Backend:** Java 21 · Spring Boot · Spring Security · JWT · Spring Data JPA / Hibernate · MapStruct · Lombok · Node.js  
**Arquitectura:** Microservicios · Arquitectura limpia / hexagonal · Patrón Outbox · Comunicación por eventos  
**Frontend:** Angular · TypeScript · HTML · CSS / SCSS  
**Bases de datos:** PostgreSQL · MongoDB · Oracle  
**Mensajería y observabilidad:** Apache Kafka · RabbitMQ · Prometheus · Grafana  
**Pruebas:** JUnit 5 · Testcontainers · ArchUnit · JaCoCo · Postman  
**DevOps y herramientas:** Docker · Jenkins · GitHub Actions · Vercel · Railway · Gradle · Git

[![Tecnologías](https://skillicons.dev/icons?i=java,spring,nodejs,angular,ts,html,css,sass,postgres,mongodb,kafka,rabbitmq,docker,githubactions,jenkins,grafana,vercel,gradle,git)](https://skillicons.dev)

---

### 🚀 Más proyectos

| Proyecto | Descripción | Stack |
|---|---|---|
| **[Microservicios Bancarios](https://github.com/MiltonGomez775/microservicios-bancarios)** ⭐ | Clientes, cuentas, movimientos y estado de cuenta en dos microservicios con arquitectura limpia, Kafka con outbox, JWT y pruebas de integración con Testcontainers. | Java 21 · Spring Boot · Kafka · PostgreSQL · Docker · Testcontainers |
| **[System HR](https://github.com/MICROSERVICIOSUQ/System_HR)** | Sistema distribuido de recursos humanos con 7 microservicios en 4 lenguajes: API Gateway con JWT, comunicación síncrona con circuit breaker y asíncrona por eventos, una base de datos por servicio, pipelines en Jenkins y observabilidad. Trabajo en equipo. | Spring Boot · Node.js/TS · FastAPI · Go · RabbitMQ · PostgreSQL · Docker · Prometheus/Grafana |
| **[FlyTrack API](https://github.com/MiltonGomez775/BackendVuelos)** | API REST para gestión de vuelos, reservas, reclamos de equipaje y notificaciones, con roles (pasajero, operador, admin). Pruebas unitarias, Docker y CI con GitHub Actions. | Spring Boot · PostgreSQL · JWT · WebSocket · Docker |
| **[FlyTrack Web](https://github.com/MiltonGomez775/FrontendVuelos)** | Frontend de FlyTrack con paneles para pasajeros y operadores. Desplegado en Vercel con pipeline automático. [Demo →](https://frontend-vuelos.vercel.app) | Angular 21 · TypeScript |
| **[Gestión de Empleados](https://github.com/MICROSERVICIOSUQ/Gestion-Empleados)** | Microservicio REST para el registro y consulta de empleados, con arquitectura en capas y manejo centralizado de errores. Trabajo en equipo. | Java 21 · Spring Boot 3.4 · Docker |
| **[Gestión Inmobiliaria API](https://github.com/MiltonGomez775/ProyectoFinalSoftwareII)** | Backend para administrar inmuebles, agenda de disponibilidad y citas de visita, con autenticación JWT y recuperación de contraseña. Trabajo en equipo con PRs. | Spring Boot · MongoDB · Spring Security |
| **[Gestión Inmobiliaria Web](https://github.com/MiltonGomez775/ProyectoFinalSoftwareII_Fronted)** | Cliente web para propietarios y clientes: publicar inmuebles, ver detalle y reservar citas. | Angular 20 (SSR) · TypeScript |
| **[Ranking de Términos](https://github.com/MiltonGomez775/RankingTerminos)** | Análisis bibliométrico: extrae abstracts de artículos en PDF, rankea los términos más frecuentes y compara el rendimiento de Counting, Radix y Bucket Sort. | Java · Apache PDFBox · Algoritmos |
| **[Sistema de Exámenes](https://github.com/MiltonGomez775/ProyectoFinalBaseDeDatos)** | Backend en capas para gestionar cursos, grupos, bancos de preguntas, exámenes y resultados. | Spring Boot · JPA · Oracle · MapStruct |

---

<sub>💡 Abierto a oportunidades y a colaborar en proyectos. ¡Escríbame!</sub>
