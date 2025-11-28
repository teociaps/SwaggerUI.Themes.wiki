This page documents known issues and workarounds for SwaggerUI.Themes.

## Expand/Collapse All Feature with Large APIs

**Affects:** [Expand/Collapse All Feature](Feature-Expand-Collapse)

**Issue:** The Expand/Collapse All buttons may not appear in the UI when dealing with APIs that have a very large number of endpoints.

**Cause:** Performance considerations prevent the feature from rendering when the endpoint count exceeds certain thresholds.

**Workaround:** For now, use the feature with APIs that have a moderate number of endpoints.

**Status:** 🔧 Currently being fixed — a patch will be released in the next version to address rendering with very large APIs.

## Reporting Issues

If you encounter a bug or issue not listed here:

1. Check the [GitHub issues](https://github.com/teociaps/SwaggerUI.Themes/issues) for similar problems
2. Review the [Migration Guides](Migration-Guide)
3. Open a [new issue](https://github.com/teociaps/SwaggerUI.Themes/issues/new?template=bug-report.yml) with:
   - Your package version
   - .NET version
   - Minimal code example
   - Browser console errors (if any)

---

**See also:**

- [Getting Started](Getting-Started) - Installation and setup
- [Troubleshooting](Getting-Started#troubleshooting) - Common configuration issues
- [Features](Features) - All library capabilities
