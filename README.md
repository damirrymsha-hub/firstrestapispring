Task 2 – Spring Boot REST API Application
Product Management REST API A Spring Boot application developed as part of Task 2, showcasing backend development skills and CRUD operations. Backend: Spring Boot / Java Database: H2 (In-memory) Testing: Verified via Postman

Technologies Used
IntelliJ IDEA
Java
Spring Boot
H2 Database
Spring Web
Spring Data JPA
Postman
Maven
We create a project with main java files:
ProductRequest
ProductResponse
Product
ProductRepository
ProductService
ProductMapper
ErrorMessageResponse
Our main tasks are to carete:
PUT Method
EXCEPTION HANDLING
ADD GET ALL AND DELETE Method
Adding Data Base
API Endpoints
URL: http://localhost:8080/api/v1/products

Step 1 Post
<img width="2559" height="1528" alt="Снимок экрана 2026-01-14 061119" src="https://github.com/user-attachments/assets/3a6f8ecc-5d1f-41cd-84e9-35c3f03c789e" />

Request body example: { "name": "1 Product" }

Result: Product is saved in database. HTTP Status: 201 Created

Step 2
<img width="2554" height="1528" alt="Снимок экрана 2026-01-14 061111" src="https://github.com/user-attachments/assets/84062dba-c6dd-468e-b0df-7245e018ffdb" />

Get Product by ID – GET

GET /api/v1/products/1

Result example: { "id": 1, "name": "1 Product" }

HTTP Status: 200 OK

Step 3
<img width="2559" height="1530" alt="Снимок экрана 2026-01-14 061102" src="https://github.com/user-attachments/assets/1da31279-19e4-4475-9223-a50d8cf88c43" />


Result example: { "id": 1, "name": "first Product" }

HTTP Status: 200 OK

Step 4
Delete Product <img width="2536" height="1428" alt="Снимок экрана 2026-01-14 062221" src="https://github.com/user-attachments/assets/f531ce9c-00a4-4c3c-a9df-240f0466ead7" />
<img width="2543" height="1447" alt="Снимок экрана 2026-01-14 062309" src="https://github.com/user-attachments/assets/0e782b07-60cb-4ab8-8bda-adb9d4110e1c" />


DELETE /api/v1/products/1

Result: Product removed from database. No content returned.

HTTP Status: 204 No Content

Step 5
Testing Data Base image
<img width="2545" height="693" alt="Снимок экрана 2026-01-14 064718" src="https://github.com/user-attachments/assets/d7ac0cf6-20a3-48f1-b579-12eb062b9c82" />

POST – create product
GET – get product by id
PUT – update product
DELETE – delete product
Results Complete CRUD functionality: Supports creating, reading, and updating products. The deletion logic is fully implemented, ensuring that removed products are no longer accessible in the system.roductRepository works without errors because Spring Data JPA automatically implements all standard methods thanks to inheritance from JpaRepository. This is one of the key principles of Spring: an interface plus an annotation results in ready‑to‑use functionality.
