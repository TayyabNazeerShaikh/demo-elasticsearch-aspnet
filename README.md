# ElasticSearch Demo

An ASP.NET Core Web API that uses Elasticsearch to index, store, and search products. It shows how to wire the NEST client into ASP.NET Core with dependency injection, and how to use full-text search, category filtering, and bulk operations.

## Tech stack

- ASP.NET Core (.NET 9)
- Elasticsearch 8.15 via NEST
- Scalar for the API reference (Development only)
- Docker and Docker Compose

## Project structure

```
ElasticSearchDemo.API/
  Controllers/ProductsController.cs   REST endpoints
  Services/                           IProductService and ProductService (Elasticsearch calls)
  Models/Product.cs                   Product model (Id, Name, Description, Category, Price)
compose.yaml                          Single-node Elasticsearch for local development
```

## Endpoints

Base route: `/api/products`

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/products` | Index a product |
| GET | `/api/products/{id}` | Get a product by ID |
| GET | `/api/products` | List all products |
| GET | `/api/products/category/{category}` | Filter by category |
| GET | `/api/products/search?searchTerm=...` | Full-text search |
| PUT | `/api/products` | Update a product |
| DELETE | `/api/products/{id}` | Delete a product |
| POST / PUT / DELETE | `/api/products/bulk` | Bulk create, update, or delete |

## Getting started

1. Start Elasticsearch:

   ```bash
   docker compose up -d
   ```

   The compose file runs a single node on `http://localhost:9200` with security disabled. Use this for local development only.

2. Run the API:

   ```bash
   cd ElasticSearchDemo.API
   dotnet run
   ```

3. In Development, open the Scalar API reference that the app serves.

The client connects to `http://localhost:9200` and uses the default index `products`.

## Notes

- The `ElasticSearchDemo.API.http` file has sample requests you can run from the IDE.
- The sample `WeatherForecast` endpoint comes from the project template and is not part of the product demo.
