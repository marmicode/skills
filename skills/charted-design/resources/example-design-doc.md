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

- `RecipeSearchPage` owns the search input and filtered recipe list.
- `RecipeRepository` service provides the full recipe catalog.
- `MealPlanRepository` service stores recipes added to the current meal plan.
- Filtering is case-insensitive substring match on recipe title.

## Diagram

```mermaid
flowchart TD
  RecipeRepository(["RecipeRepository"])
  MealPlanRepository(["MealPlanRepository"])

  RecipeSearchPage -->|"[recipes: Recipe[]]"| RecipeList
  RecipeList -->|"(recipeAdd: Recipe)"| RecipeSearchPage
  RecipeSearchPage -->|"search({query: string}): Recipe[]"| RecipeRepository
  RecipeSearchPage -->|"add({recipe: Recipe}): void"| MealPlanRepository

  classDef changed fill:#fed7aa,stroke:#ea580c,color:#000
  classDef added fill:#bbf7d0,stroke:#16a34a,color:#000

  class MealPlanRepository changed
  class RecipeSearchPage,RecipeList added

  linkStyle 0,1,2 stroke:#16a34a,stroke-width:2px
  linkStyle 3 stroke:#ea580c,stroke-width:2px
```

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

```ts
interface Recipe {
  id: string;
  title: string;
}

interface RecipeRepository {
  getRecipes(): Recipe[];
}
```

- [ ] Scaffold `RecipeSearchPage` with search input and recipe list.
- [ ] Display all recipes from `RecipeRepository`.

### Testing Strategy

#### 🚧 list recipes

- Mount `RecipeSearchPage` with fake repository returning 3 recipes.
- Assert all 3 recipes are displayed with their titles.

## 🚧 Waypoint #2 — Filter recipes

### Tasks

```ts
/**
 * Case-insensitive substring match on `title`.
 * Empty query returns every recipe.
 */
function filterRecipes(recipes: Recipe[], query: string): Recipe[];
```

- [ ] Filter recipes by case-insensitive substring match on title.
- [ ] Show "No recipes found" when filter matches nothing.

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

```ts
interface MealPlanRepository {
  addRecipe(recipe: Recipe): void;
}
```

- [ ] Add "Add to meal plan" button on each recipe row.
- [ ] Show confirmation toast after a recipe is added.

### Testing Strategy

#### 🚧 add recipe to meal plan

- Mount `RecipeSearchPage` with fake repositories.
- Click "Add to meal plan" on the first recipe.
- Assert `MealPlanRepository.addRecipe` was called with the first recipe.
- Assert confirmation toast is displayed.

# Alternatives Considered

- **Client-side regex search** — Rejected; substring match is simpler and sufficient.
- **Inline meal plan sidebar** — Rejected; out of scope; confirmation toast is enough for now.

# Kitchen Sink

## Open Questions

- Should search match recipe tags or ingredients too?
- Should the button be disabled if the recipe is already in the meal plan?

## Future Plans

- Debounce search input for large recipe catalogs.
- Show meal plan preview on the same page.
