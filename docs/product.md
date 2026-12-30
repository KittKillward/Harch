# Harch: product description

Status: draft. Nothing here is implemented yet. The build order is in [milestones.md](milestones.md).

## Problem

Counting daily calories by hand currently looks like this:

1. During the day, write in phone notes what was eaten, how many grams, and the kcal per 100 g from the label.
2. When the kcal per 100 g is unknown, take a photo of the food.
3. At the end of the day, send the notes and photos to an AI chat, which estimates the unknown items and adds everything up.

The same foods and recipes get typed in again and again, and even items with known calories have no total until the end of the day.

## Idea

Harch stores foods and recipes, so logging a meal means picking an item and entering grams. Known calories are counted instantly. Only the items that are hard to judge go to an AI, at the end of the day, as one generated prompt and a photo collage.

## Users and goals

- First, the author: daily personal use, to lose weight.
- Later, a public release. The app should look polished enough for a portfolio.

## Terms

Use these names in code and as resource keys.

| Term | Ukrainian | Meaning |
| --- | --- | --- |
| Food | Продукт | A product with known kcal per 100 g, e.g. bread or potato. Added by the user. |
| Recipe | Рецепт | The reusable description of a dish: its ingredients (foods) and their usual amounts. |
| Cooked Dish | Приготована страва | One actual cooking of a recipe: the ingredients and amounts really used, including replacements, and how much finished dish came out. |
| Served Dish | Подана страва | What was put on the plate and eaten: an amount, optional photos, and where its calories come from. |
| User Profile | Профіль користувача | Profile name and daily limit in kcal. |

### How they relate

```
Food ──< Recipe ──< Cooked Dish ──< Served Dish
```

"Derived" here means "refers to", not class inheritance. One recipe has many cookings, and one cooking has many servings.

Example: the soup recipe stays the same, but one pot has 2 kg of potato and 3 l of water, and the next has 1.5 kg and 2 l. Each pot is its own Cooked Dish with its own kcal per 100 g.

A Cooked Dish keeps its own copy of the ingredients, amounts and calorie values. Editing a recipe or food later must not change past days.

### Where a Served Dish gets its calories

1. **From a Cooked Dish:**
   - kcal per 100 g of the dish = total kcal of its ingredients / finished weight in grams × 100
   - kcal eaten = grams eaten × kcal per 100 g / 100
2. **From a Food:** grams eaten × kcal per 100 g / 100.
3. **Entered directly:** the user types kcal per 100 g for this serving, with no recipe or cooking behind it.
4. **Unknown:** no value until it is estimated by an AI.

## Main scenarios

1. **Log a known food.** Type "bread", pick it, enter grams. Calories are counted immediately.
2. **Cook and eat a recipe.** Pick the soup recipe, adjust the amounts actually used, enter the finished weight. Then log each plate from that pot by grams.
3. **Log an unknown dish.** Take a photo and optionally add a name and grams.
4. **Finish the day.** The app generates one text prompt with the day's data and one collage of the photos. The user sends both to any AI chat.
5. **Record the result.** The user enters the AI's estimate for each unknown dish and sees whether the day is over or under the daily limit.
6. **Review on the PC.** The user syncs the phone with the Windows app over Bluetooth and views the data there.

## First version

Included:

- Calories only
- Foods, recipes, cooked dishes and served dishes, all added by the user
- Instant totals for everything with known calories
- Photos, prompt generation and the collage
- User profile with a manually set daily limit
- Ukrainian interface, with all text in resource files from the start

Not included:

- Bluetooth sync with the Windows app (follows right after)
- English interface (added later through the same resource files)
- Protein, fat and carbohydrates
- Direct connection to an AI; the app only generates the prompt
- Calculating the daily limit from body parameters
- Pre-filled food database

## Decisions

- **Calories** can be calculated from a Cooked Dish or entered directly for a Served Dish.
- **AI export** happens once, at the end of the day, because free AI plans limit uploads. ChatGPT's free plan allowed 3 file uploads a day when checked in December 2026. A collage is a single image, so it uses one upload. Export per meal may come later.
- **Platforms:** Android is the main one. Windows is for viewing synced data.
- **Sync** between Android and Windows goes over Bluetooth.
- **Food data** comes only from what the user adds.
- **Localization** uses standard .NET resource files (`.resx`). Ukrainian is the main language; its culture code is `uk-UA` (`uk` is the language, `UA` the country).
- **AI result** is entered per unknown dish, not as one total for the day. The app does the adding, and an estimate can be reused.
- **Units:** amounts are in grams only, including finished soup, because calories are per 100 g.
- **Sync direction:** the PC is view-only at first, which avoids resolving conflicting edits.
- **Sync timing:** sync is not part of the first version; daily use starts without it.

## Open questions

None at the moment.
