# Product Management System (Spring Boot, no database)

Frontend (HTML + Bootstrap + JS) and backend (Spring Boot REST API) in one project.
Products are kept in memory: ProductID, ProductName, Category, Price, Quantity.
ProductID auto-increments from 1. Data resets when the app restarts.

## Requirements
- Java 17+
- Maven 3.8+  (no MySQL needed)

## Run
    mvn spring-boot:run
Open http://localhost:8080

## Structure
- controller/ProductController   REST endpoints (/api/v1/products ...)
- service/ProductService + Impl  validations, low-stock flag, sorting
- repository/ProductRepository   in-memory store + the 3 custom queries
- entity/Product, dto/ProductDTO
- static/index.html, app.js       Bootstrap UI

## Endpoints (base: /api/v1/products)
| Operation       | Method | Path                                         | Status |
|-----------------|--------|----------------------------------------------|--------|
| ProductAdd      | POST   | /api/v1/products                             | 201    |
| ProductDisplay  | GET    | /api/v1/products (optional ?sort=asc/desc)   | 200    |
| ProductGetById  | GET    | /api/v1/products/{productId}                 | 200    |
| ProductUpdate   | PUT    | /api/v1/products/{productId}                 | 200    |
| ProductDelete   | DELETE | /api/v1/products/{productId}                 | 204    |
| Rep: Price      | GET    | /api/v1/products/reports/price?minPrice=     | 200    |
| Rep: Category   | GET    | /api/v1/products/reports/category?category=  | 200    |
| Rep: TopStock   | GET    | /api/v1/products/reports/top-stock?limit=    | 200    |

## Config (application.properties)
- app.low-stock-threshold=10  (quantity below this shows the Low Stock badge)
- app.seed-data=true          (set false for an empty start)

## Docker (local)
    docker build -t product-management-system .
  docker run -p 8080:8080 product-management-system

## Deploy on Render
1. Push this project to GitHub.
2. Render dashboard -> New -> Web Service -> pick the repo -> Language: Docker -> Create.



## Live Demo : https://product-management-system-bmjn.onrender.com/



1.Dashboard

<img width="1912" height="897" alt="Screenshot 2026-12-06 185701" src="https://github.com/user-attachments/assets/573c0763-358b-4880-b144-7db9e50077d0" />


2.Adding the products

<img width="1883" height="901" alt="Screenshot 2026-12-06 185911" src="https://github.com/user-attachments/assets/e99776db-8676-43d0-873b-b4eac42eec47" />

3.Updating the product
<img width="1892" height="903" alt="Screenshot 2026-12-06 190003" src="https://github.com/user-attachments/assets/da36b8b2-4565-495f-9ac6-007477ce4336" />

4.Deleting the product

<img width="1917" height="897" alt="Screenshot 2026-12-06 190035" src="https://github.com/user-attachments/assets/a63be970-8dbe-4750-b10e-ce49581ae74d" />







   (or New -> Blueprint, which uses render.yaml)
3. Render sets the PORT variable automatically; the app reads it.
Note: free instances sleep after ~15 min idle, and in-memory data resets on every restart.
