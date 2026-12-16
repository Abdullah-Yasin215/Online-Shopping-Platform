# Online Shopping Platform

A .NET and MySQL storefront with separate customer and admin workflows. Customers can browse products and manage a cart. Administrators can maintain inventory and track orders. SignalR powers stock alerts and cart notifications.

## Customer workflows

- Browse and search products by category. Filter by size, color and price, or sort by price.
- Manage a cart and receive a live notification when an item is added.
- Use the storefront’s checkout and payment flow.

## Admin workflows

- Create, edit and delete products, manage categories, and restock inventory.
- Receive low-stock alerts and review order details and fulfillment status.

## Architecture

| Area | Implementation |
| --- | --- |
| Application | .NET, REST APIs and dependency injection |
| Identity | ASP.NET Identity with cookie and session management |
| Data | Entity Framework and MySQL |
| Live updates | SignalR |
| Interface | HTML, CSS and Bootstrap |

## Repository files

- [Visual Studio solution](train.sln)
- [Application source](train/)
- [SQL script](SQLQuery1.sql)
