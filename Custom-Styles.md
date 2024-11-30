You can customize the Swagger UI in your ASP.NET Core application by either creating a new theme from scratch by overriding CSS classes or by utilizing [CSS variables](#predefined-css-variables).

This allows you to modify the appearance of the Swagger UI theme, whether you're using the base Classic or Modern style as a starting point.


## Inline CSS Styles

Quickly apply custom CSS directly as a string:

```csharp
var cssContent = "body { background-color: #f5f5f5; }";

// Swashbuckle
app.UseSwaggerUI(cssContent, options => ...);

// NSwag
app.UseSwaggerUi(cssContent, settings => ...);
```

> [!IMPORTANT]
> Inline styles are limited and do not support [Predefined CSS Variables](#predefined-css-variables) and [Advanced Options](Advanced-Options), and they cannot inherit from Classic or Modern styles directly, unlike the following methods below.


## Embedded CSS Files

Embed your CSS file as a resource in your project and apply it as follows:

- Place the CSS file in a folder named `SwaggerThemes` in your assembly.

- Specify the file name and assembly when configuring Swagger UI:

  ```csharp
  var assembly = Assembly.GetExecutingAssembly();
  var cssFileName = "myCustomStyle.css";

  // Swashbuckle
  app.UseSwaggerUI(assembly, cssFileName, options => ...);

  // NSwag
  app.UseSwaggerUi(assembly, cssFileName, settings => ...);
  ```

> [!TIP]
> Files having the name starting with _"classic."_ or _"modern."_ automatically apply a corresponding base style.
>
> - _"classic."_ applies a traditional theme.
> - _"modern."_ enables [advanced JS features](Advanced-Options#modern-themes-only-features) and modern themes.
>
> This naming simplifies creating styles based on [predefined themes](Predefined-Themes).


## Custom Style Classes

Another powerful customization option is to create a style by inheriting from the `Style` or `ModernStyle` base classes.

This approach allows you to define new styles that automatically incorporate common base styles and, for modern themes, enable [JavaScript-related features](Advanced-Options#modern-themes-only-features).

Here's how to create a custom style:

```csharp
// Modern style
public class CustomModernStyle : ModernStyle
{
    protected CustomModernStyle(string fileName) : base(fileName)
    {
    }

    public static CustomModernStyle CustomModern => new("modernCustom.css");
}

// Classic style
public class CustomStyle : Style
{
    protected CustomStyle(string fileName) : base(fileName)
    {
    }

    public static CustomStyle Custom => new("custom.css");
}
```

Place your CSS file (e.g., _"custom.css"_) as an embedded resource in the same namespace where your custom style class is located.

Then, apply it to the Swagger UI:

```csharp
var customStyle = CustomStyle.Custom;

// Swashbuckle
app.UseSwaggerUI(customStyle, options => ...);

// NSwag
app.UseSwaggerUi(customStyle, settings => ...);
```


## Predefined CSS Variables

**SwaggerUI.Themes** provides a comprehensive set of predefined **CSS variables** for both Classic and Modern styles. These variables allow you to tweak various UI components without needing to modify the core theme directly.

For a complete list of available CSS variables, refer to the [CSS Variables](CSS-Variables) section and follow the examples and instructions to fit your design needs.

By layering these CSS variables on top of [embedded files](#embedded-css-files) or [custom style classes](#custom-style-classes), you can create a fully personalized Swagger UI experience without the need for complex customizations or core theme modifications.
