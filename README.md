# Task 2: Spring Boot REST API (Product Management)

## 📌 Description
This project is a REST API built with Java and Spring Boot for managing a product inventory. It was created as part of the "Spring Framework Apps" coursework (Task 2).

The application implements a full **CRUD** (Create, Read, Update, Delete) functionality, connects to an in-memory **H2 Database**, and uses **Swagger UI** for API documentation and testing. [cite_start]It also includes global exception handling for better error management[cite: 13, 1442, 722].

## 🛠 Technologies Used
* **Java 17**
* **Spring Boot 3.5.9**
* **Spring Web** (REST API)
* **Spring Data JPA** (Database Communication)
* **H2 Database** (In-memory storage)
* **SpringDoc OpenAPI** (Swagger UI)

## 🚀 How to Run the Project
1. Open the project in **IntelliJ IDEA**.
2. Wait for Maven to download the dependencies.
3. Run the `FirstRestApiSpringApplication` class.
4. Open your browser and access the URLs below.

## 🔗 Key URLs
* [cite_start]**Swagger UI (API Documentation & Testing):** `http://localhost:8080/swagger-ui/index.html` [cite: 768]
* **H2 Database Console:** `http://localhost:8080/console`  
  [cite_start]*(JDBC URL: `jdbc:h2:mem:testdb`)* [cite: 1459, 1485]

---

## 📸 Use Cases & Testing
Below are the details of how the application works, demonstrated using Swagger UI.

### 1. API Overview
The application exposes endpoints to manage products.
![Swagger Overview](screenshots/SwaggerOverview.jpeg)

### 2. Create a Product (POST)
**Endpoint:** `POST /api/v1/products`  
Used to add a new product to the database.
* **Input:** JSON body with the product name.
* **Output:** Status `201 Created` and the created product with its generated ID.

![POST Request](screenshots/SwaggerPost.jpeg)

### 3. Get All Products (GET)
**Endpoint:** `GET /api/v1/products`  
Retrieves a list of all products currently in the database.

![GET All Request](screenshots/get_all_request.jpeg)

### 4. Get Product by ID (GET)
**Endpoint:** `GET /api/v1/products/{id}`  
Fetches details of a single product. If the ID does not exist, a custom `ProductNotFoundException` is thrown (404 Not Found).

![GET One Request](screenshots/get_one_request.jpeg)

### 5. Update a Product (PUT)
**Endpoint:** `PUT /api/v1/products/{id}`  
Updates the name of an existing product.

![PUT Request](screenshots/put_request.jpeg)

### 6. Delete a Product (DELETE)
**Endpoint:** `DELETE /api/v1/products/{id}`  
Removes a product from the database. Returns status `204 No Content`.

![DELETE Request](screenshots/delete_request.jpeg)

### 7. Database Verification (H2 Console)
The data is persisted in the H2 in-memory database.
![H2 Console](screenshots/h2_console.jpeg)

---

## 👤 Author
* **Student Name:** Manuel Vazhakal 74143
* **University:** Vistula University