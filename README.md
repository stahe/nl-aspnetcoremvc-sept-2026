# Stapsgewijze inleiding tot het webframework ASP.NET Core MVC

**De cursus is hier online beschikbaar: [https://stahe.github.io/nl-aspnetcoremvc-sept-2026/](https://stahe.github.io/nl-aspnetcoremvc-sept-2026/)**

## Overzicht

Deze cursus biedt een stapsgewijze handleiding voor het bouwen van een MVC-webapplicatie met **ASP.NET Core MVC** (.NET 10, C#). De HTML-pagina's worden door de server gegenereerd met **Razor**-views, zonder JavaScript-framework in de browser.

Hij sluit aan op de cursus *Stapsgewijze inleiding tot het webframework NestJS* (2026) en volgt exact dezelfde structuur:

1. **28 korte voorbeelden**, elk gericht op één specifiek concept:
   - controllers, acties en routing;
   - actiemodel: parameterbinding, conversie en validatie;
   - Razor-views: templates, partiële views, helpers en Tag Helpers;
   - formulieren, validatie en het Post/Redirect/Get-patroon (TempData);
   - internationalisering (Frans/Engels);
   - gegevensbereiken: Singleton, Scoped en Transient; cookies;
   - levenscyclus van een aanvraag: middleware, filters, foutpagina's;
   - authenticatie met een JWT-token in een cookie, rollen, CAPTCHA en rate limiting;
   - gelaagde architectuur (Web / Business / DAO) met **Entity Framework Core** en **MySQL**.
2. **Een uitgebreide casus**, *RdvMedecins*: een applicatie voor het plannen van afspraken bij een medische praktijk, met drie rollen (beheerder, artsen, patiënten). De cursus geeft een gedetailleerde toelichting op elk van de bestanden.

Lezers hebben geen voorkennis van ASP.NET Core nodig: elk voorbeeld wordt regel voor regel toegelicht en de cursus vermeldt voor elk voorbeeld de exacte URL om te testen.

## Omgeving

- .NET SDK 10
- Visual Studio Code + extensie C# Dev Kit
- MySQL (bijvoorbeeld met Laragon)
- curl

## Auteur

Deze cursus is geschreven door **Claude** (Anthropic) in opdracht van Serge Tahé — september 2026.
