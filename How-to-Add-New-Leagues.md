# 🌍 How to Add New Leagues

This guide explains how to add new football leagues to the FBref scraper, so you can collect match data from any competition available on [FBref.com](https://fbref.com).

---

## Step-by-step: Adding a new league

### 1. Go to FBref’s competitions page

- Visit: [https://fbref.com/en/comps/](https://fbref.com/en/comps/)
- You’ll see a list of all leagues and tournaments

### 2. Click on the league you want

For example, to add the **Primeira Liga (Portugal)**, click on its link.

### 3. Copy the league ID from the URL

You’ll be redirected to a URL like:

https://fbref.com/en/comps/32/2023-2024/schedule/Primeira-Liga-Scores-and-Fixtures

From this URL, extract:
- **League ID**: `32`
- **Season**: `2023-2024`
- **Slug** (optional): `Primeira-Liga`

### 4. Update `leagues` in `main.py`

Open `main.py` and add the league name and ID to the `leagues` dictionary:

```python
leagues = {
    "La Liga": 12,
    "Premier League": 9,
    "Serie A": 11,
    "Ligue 1": 13,
    "Bundesliga": 20,
    "Primeira Liga": 32   # ← New league added
}
```
Make sure the name ("Primeira Liga") matches what appears in the URL slug. You can also adjust the output CSV name later if needed.

### 5. (Optional) Update seasons
You can also modify which seasons are scraped:

```python
seasons = ['2023-2024', '2022-2023', '2021-2022']
```
## 🙋 Need help?
Open an [Issue](https://github.com/your_username/fbref-scraper/issues) or check the [README](https://github.com/your_username/fbref-scraper#readme) for more info.
