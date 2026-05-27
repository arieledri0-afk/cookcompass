# CookCompass

CookCompass is a self-contained cooking planner app. 

## Features

- Kitchen onboarding with cooking level, cuisine, diet, weekly meal goal, budget, and pantry staples
- Dashboard with meals cooked, cooking streak, weekly goal progress, and shopping count
- Pantry tracker that feeds recipe generation
- Recipe idea generator based on profile and pantry ingredients
- Weekly meal planner with auto-save
- Shopping list with bought-item cleanup
- Cooking log with date, dish, servings, rating, notes, upload, and camera photo support
- Local browser storage with reset support

## Run

Open `index.html` directly in a browser.

Camera access generally requires a secure context. If opening the file directly blocks the camera, serve the folder locally:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.
