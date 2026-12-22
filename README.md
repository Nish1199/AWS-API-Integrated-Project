# Company Management System

A company-management application built with C# and .NET, split into a REST API and an MVC web client, and configured for deployment to AWS Elastic Beanstalk.

## Architecture

- **RestAPI/RestCmpMgmt** — ASP.NET Core Web API exposing company and user data over REST, organised into Controllers, DTOs, Mapping, and Services
- **RestAPI/libCmpMgmt** — shared library (models) used by the API
- **ClientCMGMGM** — ASP.NET Core MVC client that consumes the API (Controllers, Models, Views, Repository pattern)

## Tech stack

- C# / .NET (ASP.NET Core Web API + MVC)
- REST APIs with DTOs and a service layer
- AWS Elastic Beanstalk deployment configuration, Amazon RDS database

## Configuration

Database connection strings and cloud settings are supplied through configuration (`appsettings.json` / environment variables) and are not committed with real values. Provide your own `ConnectionStrings:Connection2RDS` value to run the API against a database.

## Running locally

1. Open `RestAPI/libCmpMgmt.sln` in Visual Studio and run the API project.
2. Open the client solution under `ClientCMGMGM/` and run it; it calls the API endpoints for company data.
