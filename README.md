# Banking System

A small bank web app built with ASP.NET Core MVC. It has one area for bank staff and one for customers. Built as an object-oriented programming assignment.

## What it does

**Staff**
- Create customers. The account number and PIN are generated from the customer's name, as part of the exercise.
- List all customers.
- Record deposits and withdrawals on savings and current accounts.
- Delete a customer, only when both balances are zero.

**Customers**
- Sign in with name, account number and PIN.
- Deposit and withdraw money. A withdrawal larger than the balance is refused.
- See their transaction history.

## Tech stack

- C#, ASP.NET Core MVC (.NET 6)
- Entity Framework Core with SQL Server
- Razor views styled with Bootstrap

## Where to look

| File | Contents |
| --- | --- |
| `Controllers/EmployeeController.cs` | Customer management and staff transactions |
| `Controllers/CustomerController.cs` | Customer sign-in, deposits, withdrawals and history |
| `Controllers/AccountService.cs` | Account number and PIN rules |
| `Models/` | `Customer` and `Transaction` |

These are inside `BankingSystemMVC/BankingSystemMVC`.

## Run it locally

You need the .NET SDK with the .NET 6 runtime, and SQL Server.

1. In `BankingSystemMVC/BankingSystemMVC/appsettings.json`, point `DefaultConnection` to your own SQL Server.
2. Create the database and start the app:

```bash
cd BankingSystemMVC/BankingSystemMVC
dotnet tool install --global dotnet-ef
dotnet ef database update
dotnet run
```

This is a learning project, so the sign-in is simplified and not meant for real accounts.
