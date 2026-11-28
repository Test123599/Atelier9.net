# SecureAPI_JWT — TP N°9 : Sécuriser une API avec JWT

API REST ASP.NET Core (.NET 10) avec ASP.NET Core Identity, jetons JWT et autorisation par rôles.

## Prérequis
- .NET 10 SDK
- SQL Server LocalDB (installé avec Visual Studio) ou tout SQL Server

## Lancer le projet
1. Ouvrir le dossier dans Visual Studio (`SecureAPI_JWT.csproj`) ou en terminal :
   ```
   dotnet restore
   dotnet run --launch-profile https
   ```
2. Swagger s'ouvre sur https://localhost:7005/swagger

La base `TestApiJWT` et les rôles `User` et `admin` sont créés automatiquement au démarrage.
Si votre SQL Server est différent, modifiez `ConnectionStrings:DefaultConnection` dans `appsettings.json`.

### Variante avec migrations (comme dans le TP)
Supprimer le bloc `EnsureCreated` dans `Program.cs`, puis dans la Package Manager Console :
```
add-migration initialcreate
update-database
```

## Scénario de test
1. `POST /api/Auth/register` :
   ```json
   { "firstName": "Ali", "lastName": "triki", "username": "userali", "email": "ali@gmail.com", "password": "Ali_triki2023" }
   ```
   → retourne un token, rôle `User`.
2. `POST /api/Auth/token` avec `{ "email": "ali@gmail.com", "password": "Ali_triki2023" }`.
3. `GET /WeatherForecast` avec le bouton **Authorize** (`Bearer {token}`) → **403** (rôle `User` seulement).
4. `POST /api/Auth/addrole` avec `{ "userId": "<uid de l'utilisateur>", "role": "admin" }`
   (l'Id se trouve dans la table `AspNetUsers`).
5. Refaire `POST /api/Auth/token` pour obtenir un nouveau token contenant le rôle `admin`, cliquer sur **Authorize**, puis `GET /WeatherForecast` → **200**.

Sans token : **401**.
