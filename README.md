# ECommerce Web App — layered architecture experiment

A C#/.NET 7 exploratory presentation, application and data-access decomposition for an e-commerce domain. This is a starting point for the model and architecture, not a working online shop or payment system.

## Source map
- [EComerceWebApp](EComerceWebApp): presentation project and initial Razor page.
- [ECommerce.BusinessLogic](ECommerce.BusinessLogic): application-layer project.
- [ECommerce.DataAccessLayer](ECommerce.DataAccessLayer): product/cart/address entity modeling and repository contract.
- [ECommerce.UnitTest](ECommerce.UnitTest): initial test project; the product-controller example is an empty arrange/act/assert scaffold, not a validated test.

## Review and build
Use the .NET 7 SDK and inspect the solution files and project references. Attempt `dotnet build EComerceWebApp/ECommerce.Presentation.csproj` in an isolated checkout. No build, test execution, checkout, inventory or production deployment is verified.

**Engineering value:** foundational domain modeling and separation of presentation from business and data concerns.
