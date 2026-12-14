## API findings

**Endpoint:** `GET https://v2.api.noroff.dev/recipe-book/recipes`
`/recipes` returns an error – do not use it.
Single recipe: `GET /recipe-book/recipes/<id>`
Docs: https://docs.noroff.dev/docs/v2/recipe-book/recipes

**Response:** `{ data: [...], meta: {...} }` – 58 recipes, all on one page (no pagination needed for now).

### Fields we can use

| Use             | Fields                                                                                       |
| --------------- | -------------------------------------------------------------------------------------------- |
| Recipe card     | `title`, `image.url` + `image.alt`, `prepTime`, `cookTime`, `servings`, `difficulty`, `tags` |
| Text search     | `title`, `description`, `ingredients[].name`                                                 |
| Category filter | `category`                                                                                   |
| Dietary filter  | `tags` (no dedicated diet field)                                                             |
| Detail page     | `ingredients[]` (`name`, `quantity`, `unit`), `instructions[]` (array of steps)              |

The API also supports `?search=`, `?category=` and `?difficulty=` query params. Since there are only 58 recipes, I suggest we fetch all once and filter client-side (instant, easy to debounce). Open for discussion.

### Gaps that affect the prototype

1. **Category casing is inconsistent:** `Dessert`/`dessert`, `Dinner`/`dinner`, `Snack`/`snack` → must normalise, or we get duplicate filter buttons and missing results.
2. **No diet field:** "Vegetarian" and "Lactose-free" only exist as tags → the dietary filter (persona requirement) must be built on tags.
3. **Messy tags:** `Italian`/`italian`, typo `desert`, test tags like `test`, `yum` → normalise case and consider an allow-list of tags we show.
4. **`image` can be `null`** → need a placeholder with a fixed aspect ratio (avoids layout shift / Lighthouse CLS).
5. **`tags` and `comments` can be empty** → hide empty sections.
6. "Italian" is used as a category, not only a cuisine tag – mixed meaning.
