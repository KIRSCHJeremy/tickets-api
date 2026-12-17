# tickets-api
API REST de gestion de tickets de support, développée en C# / .NET 10.

Projet personnel pour mettre en pratique .NET moderne, la conception d'API, les tests automatisés, Docker et l'intégration continue.

## Fonctionnalités prévues

- Création, consultation, modification et suppression de tickets
- Workflow de statuts (ouvert, en cours, résolu, fermé)
- Authentification JWT avec deux rôles (demandeur, agent)
- Documentation OpenAPI

## Stack technique

- C# / .NET 10, ASP.NET Core Web API
- Entity Framework Core, SQL Server
- xUnit (tests unitaires et d'intégration)
- Docker / Docker Compose, GitHub Actions

## Structure du projet

- `src/TicketsApi.Api` : API (endpoints, configuration)
- `src/TicketsApi.Core` : logique métier
- `src/TicketsApi.Data` : accès aux données
- `tests/TicketsApi.Tests` : tests

## Lancer le projet

Prérequis : SDK .NET 10.

```bash
dotnet run --project src/TicketsApi.Api
```

Vérification : `GET /health` renvoie `{"status":"OK"}`.

## Tests

```bash
dotnet test
```

## État d'avancement

- [x] Structure de la solution
- [ ] Base de données et CRUD
- [ ] Workflow de statuts
- [ ] Tests
- [ ] Authentification
- [ ] Docker et CI

## Auteur

Jeremy Kirsch, développeur C# / .NET