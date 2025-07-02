# 📊 Understanding the Stats

FBref provides a wide range of football match statistics. This guide will help you understand the key metrics scraped by this project.

---

## 🧠 Basic Info

| Field | Description |
|-------|-------------|
| `Wk` | Match week |
| `Date` | Date of the match |
| `Time` | Scheduled kickoff time |
| `Day` | Day of the week |
| `Home`, `Away` | Names of the home and away teams |
| `Venue` | Stadium name |
| `Referee` | Main referee for the match |
| `Attendance` | Crowd count (if available) |

---

## 📈 Advanced Team Stats

These are extracted from the different tabs on FBref for each match:

### Expected Goals (xG)
- **xG** stands for Expected Goals: a measure of the quality of scoring chances.
- The higher the xG, the more likely a team was to score based on shot quality.

### Possession
- Shows the % of time each team controlled the ball.
- Values typically add up to 100%.

### Corners
- Number of corner kicks taken.

### Saves
- Total goalkeeper saves from shots on target.

### Passing, Defense, Possession, Misc
- These tabs contain more detailed data like:
  - Pass completion %
  - Tackles, interceptions, blocks
  - Clearances, fouls, offsides
  - Dribbles attempted/successful

---

## 🛠 Tips

- Not all stats are available for all matches (especially very old ones).
- You can customize the scraper to collect additional metrics from the HTML using the `data-stat` attribute.

---

## 🔗 Sources

- [FBref Glossary](https://fbref.com/en/about/definitions)
- [StatsBomb Definitions](https://statsbomb.com/resources/)

