# Kochbuch (static site for Vercel)

A single-file recipe book: `index.html`. No build step, no dependencies.

## Deploy with the CLI
```bash
cd kochbuch-vercel
npx vercel          # first deploy (preview), answer the prompts
npx vercel --prod   # production deploy
```
Prompts: framework = "Other", build command = empty, output directory = `.` (current folder).

## Deploy from GitHub
1. Put this folder in a Git repository and push it.
2. In Vercel: Add New > Project > import the repository.
3. Framework Preset: Other. Leave Build Command empty. Output Directory: `.`
4. Deploy.

## Check a deployment
```bash
npx vercel inspect <deployment-url-or-id> --logs
```

## What works here
- Add, edit, delete recipes; alphabetical list; search by name or diet
- Servings stepper with scaled ingredients; shopping list with servings per recipe
- Email button (Gmail, Outlook, default mail app, copy text) and "Email auswerten"
- Export / import of all recipes as a .json file

## What is different from the Claude artifact
- Recipes are stored in the browser (localStorage) of each device, not in a shared collection.
- "Mit KI auswerten" is not available (it needs Claude); the button stays hidden.
- To move recipes between devices or people: "Rezepte exportieren" and "Rezepte importieren".
