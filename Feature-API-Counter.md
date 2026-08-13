# API Counter

Automatically append the number of operations to each tag's description in your OpenAPI document.

## Why Use It?

- ✅ **At-a-Glance Surface Area** - See how many endpoints each tag groups without expanding it
- ✅ **Zero Configuration** - One line, no manual tag description edits
- ✅ **Customizable Template** - Control exactly how the count is displayed

## Installation

API Counter ships in a separate package from the theming library — choose the one matching your Swagger generator:

| Implementation                      | Package Name                      | NuGet Command                                        |
| ------------------------------------ | ---------------------------------- | ----------------------------------------------------- |
| [**Swashbuckle**](#swashbuckle)      | `AspNetCore.SwaggerUI.Extensions`  | `dotnet add package AspNetCore.SwaggerUI.Extensions`  |
| [**NSwag**](#nswag)                  | `NSwag.AspNetCore.Extensions`      | `dotnet add package NSwag.AspNetCore.Extensions`      |

## Quick Start

### Swashbuckle

```csharp
builder.Services.AddSwaggerGen(c =>
{
    c.AppendOperationCountToTags();
});
```

### NSwag

```csharp
builder.Services.AddOpenApiDocument(c =>
{
    c.AppendOperationCountToTags();
});
```

By default, each tag description gets ` (operations: {count})` appended.

## Customization

Pass a custom message template — it must contain a `{0}` placeholder for the count:

```csharp
c.AppendOperationCountToTags(" [{0} endpoints]");
// "Users [12 endpoints]"

c.AppendOperationCountToTags(" (APIs: {0})");
// "Users (APIs: 12)"
```

## Compatibility

API Counter modifies the generated OpenAPI document directly, so it works regardless of which [theme](Predefined-Themes) or [advanced UI feature](Advanced-Options) you have enabled — it's fully independent of `AspNetCore.SwaggerUI.Themes` / `NSwag.AspNetCore.Themes` and can be used with or without them.

## Next Steps

- [Explore All Features](Features) - See what else is available
- [Report an issue](https://github.com/teociaps/SwaggerUI.Themes/issues) if the count doesn't match what you expect

---

← [Back to Features](Features)
