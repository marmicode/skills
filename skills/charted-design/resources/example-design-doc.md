# Goals

- Users building a weekly meal plan struggle to find relevant recipes in a large catalog.
- Picking recipes for the plan takes too many steps and breaks the planning flow.
- Users need confidence they found the right recipe before committing it to the plan.

# Non-Goals

- No server-side search or pagination.
- No recipe editing or creation from this page.
- No meal plan scheduling by day or drag-and-drop ordering.

# Desired Behavior

- [ ] User sees a search input and a list of recipes below it.
- [ ] Typing in the search input filters visible recipes by title.
- [ ] Clearing the search input shows all recipes again.
- [ ] Each recipe row has an "Add to meal plan" button.
- [ ] Clicking "Add to meal plan" adds the recipe and shows a confirmation.
- [ ] Empty search results show a "No recipes found" message.

# Design

- `RecipeSearchPage` owns the search query state and renders `RecipeList`.
- `RecipeRepository` (existing, unchanged) supplies the full recipe catalog.
- `MealPlanRepository` (existing, changed) stores recipes added to the active meal plan.

## Component Diagram

```mermaid
flowchart TD
  RecipeRepository(["RecipeRepository"])
  MealPlanRepository(["MealPlanRepository"])

  RecipeSearchPage -->|"[recipes: Recipe[]]"| RecipeList
  RecipeList -->|"(recipeAdd: Recipe)"| RecipeSearchPage
  RecipeSearchPage -->|"getRecipes(): Recipe[]"| RecipeRepository
  RecipeSearchPage -->|"addRecipe(recipe: Recipe): void"| MealPlanRepository

  classDef changed fill:#fed7aa,stroke:#ea580c,color:#000
  classDef added fill:#bbf7d0,stroke:#16a34a,color:#000

  class MealPlanRepository changed
  class RecipeSearchPage,RecipeList added

  linkStyle 0,1,2 stroke:#16a34a,stroke-width:2px
  linkStyle 3 stroke:#ea580c,stroke-width:2px
```

## Contracts & Logic

Extends `MealPlanRepository` with `addRecipe` and introduces a client-side `filterRecipes` helper (case-insensitive substring match on `title`).

<details>
<summary>TypeScript contracts & filtering pseudo-code</summary>

```ts
interface MealPlanRepository {
  addRecipe(recipe: Recipe): void;
}

/**
 * Empty or whitespace-only query returns every recipe.
 */
function filterRecipes(recipes: Recipe[], query: string): Recipe[] {
  const normalized = query.trim().toLowerCase();
  if (!normalized) return recipes;
  return recipes.filter((recipe) => recipe.title.toLowerCase().includes(normalized));
}
```

</details>

# Waypoint Plan

```mermaid
flowchart LR
  WP1["Waypoint #1<br>List recipes"]
  WP2["Waypoint #2<br>Filter recipes"]
  WP3["Waypoint #3<br>Add recipe to meal plan"]

  WP1 --> WP2
  WP1 --> WP3
```

## 🚧 Waypoint #1 — List recipes

### Tasks

- [ ] Scaffold `RecipeSearchPage` and `RecipeList` with the inputs/outputs from `# Design`.
- [ ] Load and render recipes from `RecipeRepository.getRecipes()`.

### Testing Strategy

#### 🚧 list recipes

- Mount `RecipeSearchPage` with fake repository returning 3 recipes.
- Assert all 3 recipes are displayed with their titles.

## 🚧 Waypoint #2 — Filter recipes

### Tasks

- [ ] Implement `filterRecipes` from `# Design` and wire the search input in `RecipeSearchPage`.
- [ ] Show "No recipes found" when the filtered list is empty.

### Testing Strategy

#### 🚧 filter recipes with matching query

- Mount `RecipeSearchPage` with fake repository returning 3 recipes.
- Type "pasta" in search input.
- Assert only matching recipes are displayed.

#### 🚧 filter recipes with no results

- Mount `RecipeSearchPage` with fake repository returning 3 recipes.
- Type "xyz" in search input.
- Assert "No recipes found" message is displayed.

## 🚧 Waypoint #3 — Add recipe to meal plan

### Tasks

- [ ] Add `addRecipe` to `MealPlanRepository` (and its fake) per `# Design`.
- [ ] Wire the "Add to meal plan" action from `RecipeList` through `RecipeSearchPage` and show a confirmation toast.

### Testing Strategy

#### 🚧 add recipe to meal plan

- Mount `RecipeSearchPage` with fake repositories.
- Click "Add to meal plan" on the first recipe.
- Assert `MealPlanRepository.addRecipe` was called with the first recipe.
- Assert confirmation toast is displayed.

# Alternatives Considered

| Decision | Chosen | Rejected | Why |
|---|---|---|---|
| Search matching | Case-insensitive substring | Client-side regex | Simpler, predictable, no regex escaping edge cases |
| Add feedback | Confirmation toast | Inline meal plan sidebar | Out of scope for this iteration; toast gives immediate confirmation |

# Kitchen Sink

## Open Questions

- Should search match recipe tags or ingredients too?
- Should the button be disabled if the recipe is already in the meal plan?

## Future Plans

- Debounce search input for large recipe catalogs.
- Show meal plan preview on the same page.
