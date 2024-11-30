# Swashbuckle.AspNetCore.SwaggerUI

Customize your Swashbuckle API documentation UI by using **AspNetCore.SwaggerUI.Themes** in ASP.NET Core:

1. Install the package using .NET CLI or NuGet Package Manager:

   ```bash
   dotnet add package AspNetCore.SwaggerUI.Themes
   ```

   or

   ```bash
   Install-Package AspNetCore.SwaggerUI.Themes
   ```

2. In your `Program.cs` file, add the style through the `Style` or `ModernStyle` class as new parameter of `app.UseSwaggerUI()` method:

   ```csharp
   using AspNetCore.Swagger.Themes;

   ...

   app.UseSwaggerUI(ModernStyle.Dark, options => ...);
   ```

   This code enables the chosen theme for Swagger UI in your application.

> [!NOTE]
> Using the `InjectStylesheet()` method in the Swagger UI configuration will override the provided style.
>
> See [here](Custom-Styles) how to inject custom styles.

## Example Project

Take a look to the Swashbuckle-based sample project [here](https://github.com/teociaps/SwaggerUI.Themes/tree/main/samples/Sample.AspNetCore.SwaggerUI.Swashbuckle).


# NSwag.AspNetCore

Customize your NSwag API documentation UI by using **NSwag.AspNetCore.Themes** in ASP.NET Core:

1. Install the package using .NET CLI or NuGet Package Manager:

   ```bash
   dotnet add package NSwag.AspNetCore.Themes
   ```

   or

   ```bash
   Install-Package NSwag.AspNetCore.Themes
   ```

2. In your `Program.cs` file, add the style through the `Style` or `ModernStyle` class as new parameter of `app.UseSwaggerUi()` method:

   ```csharp
   using AspNetCore.Swagger.Themes;

   ...

   app.UseSwaggerUi(ModernStyle.Dark, settings => ...);
   ```

   This code enables the chosen theme for Swagger UI in your application.

> [!NOTE]
> Setting the `CustomInlineStyles` property while configuring the NSwag settings will override the provided style.
>
> See [here](Custom-Styles) how to inject custom styles.

## Example Project

Take a look to the NSwag-based sample project [here](https://github.com/teociaps/SwaggerUI.Themes/tree/main/samples/Sample.AspNetCore.SwaggerUI.NSwag).


# Troubleshooting

**Styles and JavaScript resources are cached by default.**

If changes to a style or settings are not reflected immediately:

- Refresh your browser cache.

- Clear local storage to ensure the latest version is loaded.
