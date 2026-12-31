# Catalog service

Manages products: listing, details, creation, updates and stock.

## Endpoints
- GET /health: returns { status: "ok" }
- GET /products: list products, with pagination and category filter
- GET /products/:id: get one product
- POST /products: create a product
- PATCH /products/:id: update details or stock

## Product fields
name, description, price, category, stock, createdAt

## Design decisions
1. Why is price stored as an integer in paise, not a decimal?
   (your answer)
2. What stops two buyers taking the last item?
   (your answer)