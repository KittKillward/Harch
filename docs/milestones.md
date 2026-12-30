# Harch: milestones

Status: draft. The order is chosen so that the app becomes useful every day as early as possible. Terms are defined in [product.md](product.md).

## M1. Foundation

- Template sample pages removed, basic navigation in place
- Local database on the device
- Ukrainian resource file; no interface text hard-coded in components
- User profile: name and daily limit
- Test project for the calorie calculations

**Done when:** the app runs on the author's Android phone, and the profile is still there after a restart.

## M2. Foods and daily log

- Add, edit and search foods
- Log a served dish from a food, or with kcal per 100 g entered directly
- Day view: list of what was eaten, total, and comparison with the daily limit

**Done when:** a day made up only of known foods can be logged without phone notes.

## M3. Recipes and cooked dishes

- Recipes with ingredients and usual amounts
- Cooked dish: start from a recipe, change amounts or ingredients, enter the finished weight
- Log a served dish from a cooked dish

**Done when:** two different pots of the same soup give their own correct calories per plate.

## M4. Photos and AI export

- Take or attach photos to a served dish
- Mark a served dish as unknown
- Generate the end-of-day prompt and photo collage, and share them to another app
- Enter the AI's estimate for each unknown dish and see the final total for the day

**Done when:** the whole current routine, including unknown dishes, works through the app. This completes the first version.

## M5. Bluetooth sync with Windows

- Start with a small experiment that sends data from the phone to the PC. .NET MAUI has no built-in Bluetooth API, so this needs platform code or a library such as 32feet.NET. It is not yet confirmed that it works in our unpackaged Windows app.
- Transfer of the data and photos
- View-only Windows layout for days and history

**Done when:** a day logged on the phone can be viewed on the PC after a sync.

**Affects M1:** records should have globally unique IDs and a last-changed time from the start, so that sync doesn't require rebuilding the database.

## M6. Polish and release

- Consistent visual design, app icon and splash screen
- English interface
- Real application ID and license details in place of the template placeholders
- Signed release build and screenshots for the portfolio

**Done when:** someone else can install and use the app without help.

## Later ideas

- Daily limit calculated from body parameters
- Protein, fat and carbohydrates
- Export per meal
- Direct connection to an AI
