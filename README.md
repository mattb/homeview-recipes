# HomeView Recipes

A dependency-free static recipe renderer with schema.org Recipe JSON-LD for testing Safari's native recipe experience on Apple HomeView.

## Deploy

In Settings → Pages, choose Deploy from a branch, main, / (root), and Save. The expected site is https://mattb.github.io/homeview-recipes/ (subject to any custom domain).

## Use

Open the site in Safari. The default example is spicy turkey and orzo soup. Expand Edit recipe / generate link, paste a Recipe JSON object, and generate a URL. Open that URL on the iPhone and hand it off to HomeView. No backend or dependencies.

The URL format is `?recipe=` followed by `encodeURIComponent(JSON.stringify(recipe))`. Standard URLSearchParams encoding also works. Required fields: name, recipeIngredient (array of strings), recipeInstructions (array of strings or HowToStep objects). Optional: description, recipeYield, prepTime, cookTime, totalTime (ISO 8601 durations), image (HTTPS URL). Nested HowToSection steps are flattened. The renderer adds @context and @type automatically. Recipe contents are visible in the URL; avoid private information. Very large recipes may exceed browser or handoff URL limits.

## Compatibility test

Compare the default dynamic page with `turkey-orzo.html`, which includes static JSON-LD in the original HTML. Native HomeView parsing of JavaScript-injected metadata has not been verified. Neither example has a cover image; if required, test a dynamic recipe with a real HTTPS image URL.
