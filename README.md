# ParkingAreaManagementSystem (ParkMaster)

> **Note:** This is a **3-person university group project** developed for the **CIF205 – Web Design and Programming** course at Adana Alparslan Türkeş Bilim ve Teknoloji Üniversitesi (ATÜ).

A web-based parking area management system built with **ASP.NET MVC 5**, **Entity Framework**, and **SQL Server LocalDB**.

## Team Members & Contributions

This project was developed collaboratively by three teammates:

- **Zeynep Seyhan İslah** — Database design and Entity Framework data layer components
- **Sevde Nur Karatut** — Frontend views (Razor/HTML/CSS) and client-side JavaScript (`site.js`)
- **Ayşenur Soydan** — Backend MVC controllers and application logic

## Key Features

- **Authentication & Role Management:** Login flow with session-based Admin and User access (`AccountController`, `UserController`).
- **Floor & Parking Spot Management:** Listing, dynamic filtering (using deferred `AsQueryable()` execution), creation, updates, and protected deletion preventing removal of occupied spots or spots with active/historical entry-exit records (`FloorController`, `ParkingSpotController`).
- **Vehicle & Entry/Exit Tracking:** Vehicle registration, active parking tracking, and entry/exit logging (`VehicleController`, `EntryExitController`).
- **Subscriptions & User Views:** Subscription management, available spots view, user vehicles, and payment pages (`SubscriptionController`, `HomeController`).

## Tech Stack

- **Backend:** C#, ASP.NET MVC 5 (.NET Framework)
- **ORM & Database:** Entity Framework (EDMX Model First), SQL Server LocalDB
- **Frontend:** Razor Views (`.cshtml`), HTML, CSS, JavaScript

## Getting Started (Local Setup)

1. Clone this repository to a short path outside OneDrive (e.g., `C:\SOFTWARE\ParkingAreaManagementSystem`).
2. Open `ParkingAreaManagementSystem.sln` in Visual Studio.
3. Restore NuGet packages (**Solution Explorer → Right-click Solution → Restore NuGet Packages**).
4. Place the database files (`ParkingArea.mdf` and `ParkingArea_log.ldf`) into `ParkingAreaManagementSystem\App_Data\` (excluded from Git via `.gitignore`). Reference SQL scripts (`SQLQuery1.sql`, `SQLQuery2.sql`, `SQLQuery3.sql`, `SQLQuery10.sql`) are included in the root folder.
5. Rebuild the solution (**Build → Rebuild Solution**) and run the project with `Ctrl + F5`.

## Academic Integrity

Originally collaborated on in our team repository for CIF205 and archived here with full credit to all team members for portfolio documentation.
