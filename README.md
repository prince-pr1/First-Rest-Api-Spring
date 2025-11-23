# First REST API Spring Project (Task 2) 
// NDAYISHIMIYE Birezi Prince 
Stu id: 73704


## Description
This is a backend REST API application developed using Java and the Spring Framework. It allows users to manage a catalogue of products (Create, Read, Update, Delete) and uses an in-memory H2 database for storage. The project also includes Swagger UI for API documentation and testing.

## Technologies Used
* **Java 21**
* **Spring Boot 3.3.0**
* **Spring Data JPA** (Database communication)
* **H2 Database** (In-memory SQL database)
* **Swagger UI / OpenAPI** (API Documentation)
* **Maven** (Dependency Management)

---

## How to Run
1.  Clone this repository.
2.  Open the project in IntelliJ IDEA.
3.  Run the `FirstRestApiSpringApplication.java` class.
4.  The server will start on `http://localhost:8080`.

---

## API Documentation (Swagger UI)
The application includes Swagger UI to visualize and interact with the API endpoints.
* **URL:** `http://localhost:8080/swagger-ui/index.html`


*(Screenshot showing the list of all endpoints in the browser)*

![img.png](img.png)


## Database (H2 Console)
The application uses an H2 in-memory database.
* **URL:** `http://localhost:8080/console`
* **JDBC URL:** `jdbc:h2:mem:testdb`
* **Username:** `sa`
* **Password:** *(Empty)*

console login page
![img_1.png](img_1.png) 

H2 database query response
![img_2.png](img_2.png)

---
## Endpoints & Use Cases

### 1. Create a Product (POST)
Creates a new product in the database.
* **URL:** `/api/v1/products`
* **Body:**
    ```json
    {
      "name": "insert1"
    }
    ```
* **Response Status:** `201 Created`
![img_3.png](img_3.png)
* 
* **Database reflecting insertation** `

![img_4.png](img_4.png)


### 2. Get All Products (GET)
Retrieves a list of all available products.
* **URL:** `/api/v1/products`
* **Response Status:** `200 OK`

![img_5.png](img_5.png)

### 3. Get Product by ID (GET)
Retrieves a specific product by its unique ID.
* **URL:** `/api/v1/products/{id}`
* **Example:** `/api/v1/products/1`
* **Response Status:** `200 OK` 

![img_6.png](img_6.png)

* **Response Status:** `404 Not Found` (if ID does not exist).





### 4. Update Product (PUT)
Updates the name of an existing product.
* **URL:** `/api/v1/products/{id}`
* **Body:**
    ```json
    {
      "name": "Updated Name"
    }
    ```
* **Response Status:** `200 OK`

![img_8.png](img_8.png)

* **Database reflection:**

![img_10.png](img_10.png)

**Important Note on PUT Requests**

When updating a product using the PUT method, the application is designed to preserve the database's integrity.

Source of Truth: The application uses the ID provided in the URL path (e.g., /api/v1/products/2) to identify which record to update.

Immutable IDs: The ID field inside the JSON request body is intentionally ignored during the update process. This ensures that Primary Keys (IDs) remain stable and are not accidentally overwritten or changed, which is best practice.

Example: Even though we sent a request to .../products/2 with the body {"id": 22, "name": "update1"}, the API will update the product with ID 2. It will not change the ID to 22. 


### 5. Delete Product (DELETE)
Removes a product from the database.
* **URL:** `/api/v1/products/{id}`
* **Response Status:** `204 No Content`

![img_11.png](img_11.png)

* **Database reflection:**

![img_12.png](img_12.png)


## Error Handling
The application handles errors gracefully. If a user requests an ID that doesn't exist, the API returns a friendly 404 JSON response instead of a 500 Server Error.


![img_7.png](img_7.png)

**Product not found on put**

![img_13.png](img_13.png)

