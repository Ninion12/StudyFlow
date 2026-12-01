# StudyFlow — Student Academic Platform

A mobile-first StudyFlow rebuild based on the design direction and feature notes from the earlier project. **Quizzes have been removed**: there is no quiz page, quiz navigation item, quiz feature or quiz content.

## Design to preserve
- Forest-green academic identity with calm, uncluttered cards and generous spacing.
- Mobile-first responsive layout with a collapsible phone navigation.
- Dark appearance by default, with a visible switch back to a clean white/light appearance.
- Friendly, readable typography and clear assignment status indicators.
- Landing/authentication visual treatment, dashboard, assignments, planner, resources, progress and profile/settings.

## Included
- React + TypeScript + Vite frontend.
- Home dashboard, assignments, study planner, resources, progress and profile/settings screens.
- Add/complete assignment interactions stored in this browser for the preview.
- Light/dark theme switch.
- Sign-in/sign-up preview flow (local demo identity; not secure production authentication).
- ASP.NET Core 10 API starter with ASP.NET Identity, JWT login/register, PostgreSQL EF Core, assignment endpoints and public resources endpoint.
- Windows setup instructions below.

## Run the frontend on Windows
1. Install Node.js LTS and (for the API) the .NET 10 SDK.
2. Extract this ZIP to a folder such as `C:\\StudyFlow`.
3. Open PowerShell in that folder.
4. Run `npm install`.
5. Run `npm run dev`.
6. Open the local address printed by Vite (normally `http://localhost:5173`).

The frontend currently runs in browser preview mode. It stores demo tasks and the demo display name in local browser storage. The API is scaffolded separately and is not yet wired into the frontend's login/task screens.

## Run the API (optional development setup)
1. Install PostgreSQL and create a database named `studyflow`.
2. Update `backend/StudyFlow.Api/appsettings.json` with your local database connection string.
3. Replace the placeholder JWT key with a long random secret (at least 32 characters). Never commit real secrets.
4. In PowerShell:
   ```powershell
   cd backend\\StudyFlow.Api
   dotnet restore
   dotnet tool install --global dotnet-ef
   dotnet ef migrations add InitialCreate
   dotnet ef database update
   dotnet run
   ```
5. Check `/api/health` on the API's local address.

## Important before real deployment
- Configure HTTPS, secure JWT secrets, production CORS, rate limiting and account recovery.
- Add email verification and password-reset flows before public launch.
- Connect the frontend auth and assignment screens to the API.
- Add database migrations to source control and test on your Windows machine.
- Configure Resend email and Web Push/VAPID credentials only in backend secrets.
- Run `npm run build` and `dotnet test`/API integration tests after the remaining integration work.

## Current honest status
This is a **fresh reconstruction**, not the original recovered source archive. The frontend is a functional UI prototype; the API is a starter implementation. Live email, push notifications, full backend integration, translations and production security are not represented as completed. No private keys or credentials are included.
