SwaggerUI.Themes comes with **six professionally designed themes** that work out of the box. All themes include modern features like animations, enhanced UI elements, and support for advanced options.

## Available Themes

| Theme          | Description                               | Best For                                   |
| -------------- | ----------------------------------------- | ------------------------------------------ |
| **Dark**       | Sleek dark theme with cool colors         | Night-time development, reduced eye strain |
| **Light**      | Clean, bright theme with subtle colors    | Daytime use, presentations                 |
| **Forest**     | Nature-inspired green tones               | Environmental/eco-friendly APIs            |
| **DeepSea**    | Deep ocean blue palette                   | Data/analytics platforms                   |
| **Desert**     | Warm desert sand colors                   | Creative/design APIs                       |
| **Futuristic** | Vibrant neon colors with a tech aesthetic | Modern/cutting-edge projects               |

## Theme Showcase

### Dark Theme

A sophisticated dark theme, perfect for reduced eye strain during long development sessions.

```csharp
app.UseSwaggerUI(Theme.Dark);
```

![dark theme example image]

### Light Theme

A clean, bright theme that maintains readability with a professional appearance.

```csharp
app.UseSwaggerUI(Theme.Light);
```

![light theme example image]

### Forest Theme

Nature-inspired with calming green tones, ideal for eco-friendly or outdoor-related APIs.

```csharp
app.UseSwaggerUI(Theme.Forest);
```

![forest theme example image]

### DeepSea Theme

Deep oceanic blues create a focused, professional environment for data-heavy APIs.

```csharp
app.UseSwaggerUI(Theme.DeepSea);
```

![deepsea theme example image]

### Desert Theme

Warm, inviting desert colors provide a unique and creative visual experience.

```csharp
app.UseSwaggerUI(Theme.Desert);
```

![desert theme example image]

### Futuristic Theme

Vibrant neon colors with a modern, tech-forward aesthetic for cutting-edge projects.

```csharp
app.UseSwaggerUI(Theme.Futuristic);
```

![futuristic theme example image]

## Theme Features

All themes include:

- **Modern Design** - Contemporary UI with smooth animations
- **Consistent Styling** - Unified design language across all components
- **Performance-Optimized** - Minified CSS by default
- **Customizable** - Override with [CSS Variables](CSS-Variables)

## Advanced Features

Enable additional UI enhancements on any theme:

```csharp
app.UseSwaggerUI(Theme.Forest, options =>
{
    options.EnableAllAdvancedOptions();
});
```

This enables:

- **Pinnable Topbar** - Keep the API info bar accessible
- **Back to Top Button** - Quick navigation to page top
- **Sticky Operations** - Operation tags stay visible when scrolling
- **Expand/Collapse All** - Bulk operation management
- **Theme Switcher** - Let users change themes at runtime

Learn more in [Advanced Options](Advanced-Options).

## Choosing Your Theme

**Consider your use case:**

- **Internal APIs**: Dark or Light for classic professional look
- **Public APIs**: Forest, DeepSea, or Desert for distinctive branding
- **Developer Tools**: Dark or Futuristic for modern feel
- **Client Presentations**: Light or Forest for approachable appearance

**Try multiple themes** to find the best fit for your project!

## Next Steps

- [Create Custom Themes](Custom-Themes) - Build your own theme
- [Enable Advanced Options](Advanced-Options) - Add more features
- [Use CSS Variables](CSS-Variables) - Customize theme colors

[Light Theme Example Image]: https://raw.githubusercontent.com/teociaps/SwaggerUI.Themes/refs/heads/main/samples/screenshots/modern-light.png
[Dark Theme Example Image]: https://raw.githubusercontent.com/teociaps/SwaggerUI.Themes/refs/heads/main/samples/screenshots/modern-dark.png
[Forest Theme Example Image]: https://raw.githubusercontent.com/teociaps/SwaggerUI.Themes/refs/heads/main/samples/screenshots/modern-forest.png
[DeepSea Theme Example Image]: https://raw.githubusercontent.com/teociaps/SwaggerUI.Themes/refs/heads/main/samples/screenshots/modern-deepsea.png
[Desert Theme Example Image]: https://raw.githubusercontent.com/teociaps/SwaggerUI.Themes/refs/heads/main/samples/screenshots/modern-desert.png
[Futuristic Theme Example Image]: https://raw.githubusercontent.com/teociaps/SwaggerUI.Themes/refs/heads/main/samples/screenshots/modern-futuristic.png
