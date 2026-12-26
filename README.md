# ParkingAreaManagementSystem (ParkMaster)

> **Note:** A **3-person university group project** developed for the **CIF205 – Web Design and Programming** course at Adana Alparslan Türkeş Bilim ve Teknoloji Üniversitesi (ATÜ).

A web-based parking area management system built with **ASP.NET MVC 5**, **Entity Framework**, and **SQL Server LocalDB**.

## Team Members & Contributions

This project was developed collaboratively by three teammates:

- **Zeynep Seyhan İslah** — Database design and Entity Framework data layer components
- **Sevde Nur Karatut** — Frontend views (Razor/HTML/CSS) and client-side JavaScript (`site.js`)
- **Ayşenur Soydan** — Backend MVC controllers and application logic

## Key Features

- **Authentication & Role Management:** Session-based login flow separating Admin and User access (`AccountController`, `UserController`).
- **Floor & Parking Spot Management:** Listing, dynamic filtering with deferred `AsQueryable()` execution, creation, updates, and protected deletion preventing removal of occupied spots or spots with active/historical entry-exit records (`FloorController`, `ParkingSpotController`).
- **Vehicle & Entry/Exit Tracking:** Vehicle registration, active parking tracking, and entry/exit logging (`VehicleController`, `EntryExitController`).
- **Subscriptions & User Views:** Subscription management, available spots view, user vehicles, and payment pages (`SubscriptionController`, `HomeController`).

## Tech Stack

- **Backend:** C#, ASP.NET MVC 5 (.NET Framework)
- **ORM & Database:** Entity Framework (EDMX Model First), SQL Server LocalDB
- **Frontend:** Razor Views (`.cshtml`), HTML, CSS, JavaScript

## Getting Started (Local Setup)

1. Clone this repository to a short path outside OneDrive (for example, `C:\Projects\ParkingAreaManagementSystem`).
2. Open `ParkingAreaManagementSystem.sln` in Visual Studio.
3. Restore NuGet packages (**Solution Explorer → Right-click Solution → Restore NuGet Packages**).
4. Set up the SQL Server LocalDB database:
   - Either run the SQL scripts in the `database/` folder in order against LocalDB, or generate the database schema directly from the `.edmx` model (**Generate Database from Model**).
   - Verify that the connection string in `Web.config` points to your local `.mdf` file under `ParkingAreaManagementSystem\App_Data\` (database files are excluded from Git via `.gitignore`).
5. Rebuild the solution (**Build → Rebuild Solution**) and run the project with `Ctrl + F5`.

## Future Improvements

- Migrating session-based authentication to **ASP.NET Core Identity** with salted password hashing
- Upgrading the project to **.NET 8 (ASP.NET Core MVC)** and **Entity Framework Core (Code First)**
- Extracting business rules into dedicated **Service / Repository layers** and adding unit tests for core workflows

## Academic Integrity

Originally built collaboratively in our team repository for CIF205 and documented here with full credit to all team members for portfolio purposes.
