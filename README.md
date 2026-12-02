# CalculatorApi

A small ASP.NET Core Web API (C#) that does basic arithmetic over HTTP. A practice project for controllers, dependency injection and a service layer behind an interface.

## Endpoints

All are `GET` and take two numbers in the query string, `a` and `b`.

| Endpoint | Result |
|---|---|
| `/api/calculator/add?a=1&b=2` | a + b |
| `/api/calculator/subtract?a=5&b=2` | a - b |
| `/api/calculator/multiply?a=3&b=4` | a * b |
| `/api/calculator/divide?a=8&b=2` | a / b |

Dividing by zero returns `400 Bad Request` with a JSON message: "Division by zero is not allowed."

## Structure

- `Controllers/CalculatorController.cs`: the endpoints.
- `Services/ICalculatorService.cs` and `CalculatorService.cs`: the arithmetic.
- `BLL/`: an empty class library from the solution template.

## Run it

Needs the .NET SDK.

```bash
cd CalculatorApi
dotnet run
```

The `CalculatorApi.http` file has sample requests.
