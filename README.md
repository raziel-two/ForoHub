# 💬 ForoHub - Challenge Alura & Oracle Next Education

¡Bienvenido a **ForoHub**! Esta es una **API REST** robusta desarrollada en **Java con Spring Boot** que replica el funcionamiento de un foro de discusión. Permite gestionar tópicos, respuestas, cursos y usuarios, garantizando la persistencia de datos y la seguridad de la información.

Este desafío forma parte del programa **Oracle Next Education (ONE)** y pone en práctica el desarrollo de servicios backend modernos, integración con bases de datos relacionales y protocolos de seguridad.

## 🚀 Funcionalidades

- **CRUD de Tópicos:** Creación, consulta, actualización y eliminación de discusiones de forma eficiente.
- **Persistencia:** Almacenamiento seguro de toda la información en una base de datos **MySQL**.
- **Migraciones:** Control de versiones del esquema de la base de datos mediante **Flyway**.
- **Validaciones:** Reglas de negocio aplicadas con **Jakarta Validation** para evitar datos inconsistentes.

## 🔐 Seguridad y Autenticación

La API implementa un modelo de autenticación **Stateless**:

1. **Login:** El usuario realiza una petición `POST` al endpoint `/login` enviando sus credenciales.
2. **Obtención del Token:** El servidor valida los datos y responde con un **JSON Web Token (JWT)**.
3. **Peticiones Autorizadas:** Para acceder a los recursos protegidos, se debe incluir el token en el encabezado de cada petición:
   `Authorization: Bearer <tu_token_aquí>`

## 📌 Endpoints de Tópicos

| Método | URL | Descripción | Acceso |
| :--- | :--- | :--- | :--- |
| **POST** | `/login` | Autenticación del usuario | 🔓 Público |
| **GET** | `/topicos` | Listar todos los tópicos | 🔐 Protegido |
| **POST** | `/topicos` | Crear un nuevo tópico | 🔐 Protegido |
| **GET** | `/topicos/{id}` | Detalles de un tópico específico | 🔐 Protegido |
| **PUT** | `/topicos/{id}` | Actualizar información de un tópico | 🔐 Protegido |
| **DELETE** | `/topicos/{id}` | Eliminar un tópico | 🔐 Protegido |



## 🔧 Configuración del Entorno

1. **Prepara la Base de Datos:**
    - Crea una base de datos en MySQL llamada `foro_hub`.
    - Configura tus credenciales en el archivo `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/foro_hub
   spring.datasource.username=tu_usuario
   spring.datasource.password=tu_contraseña

2. **Define la Seguridad:**
    - En el mismo archivo, define una clave secreta para la firma de los tokens:
    `api.security.token.secret=tu_clave_secreta_aqui` 

3. **Ejecucion:**
    - Inicia el proyecto desde tu IDE o mediante la terminal con el comando:
    `mvn spring-boot:run`

## 🧠 Conceptos Aplicados
- **Arquitectura REST:** Diseño de endpoints siguiendo las mejores prácticas de verbos HTTP.
- **Seguridad:** Implementación de filtros de seguridad y manejo de JWT.
- **Mapeo de Datos (DTO):** Para la transferencia de datos entre cliente y servidor..

## 🛠️ Tecnologías usadas

- **Java 17**
- **Spring Boot 3**
- **Spring Security**
- **Spring Data JPA**
- **MySQL**
- **Flyway**
- **Auth0 JWT**
- **Maven**

## 👩‍💻 Autor
Challenge de Alura Latam, Creado por **Raziel** 💙


## 📂 Estado del proyecto
✅ **Completado**