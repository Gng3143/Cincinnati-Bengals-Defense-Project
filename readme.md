# Cinncinatti Bengals Defense Project


## Introduction

This project is looking at the all of the teams in the National Football
League and their defenses. I first used ESPN’s API of the each team’s
statistics and is in a JSON format. I first brought in only the
Cincinatti Bengals statistics. Specifically, I got their opponents’
passing, recieving, and rushing as well as general statistics and their
defensive interceptions. I put each of the stats into a DataFrame. Then
created a fuction to grab all of the data for each team. I then I had to
load the images from ESPN for the visualizations. Lastly, I created 3
different plots to show how the defenses do against passing, recieving,
and rushing.

## Getting Cinncinati Bengals data

First, I am requesting the ESPN API to get the Cincinatti Bengals
opponent passing, rushing, and receiving statistics (categories) as well
as general defensive statistics and own defensive interceptions. I
created a DataFrame for each category. Then I create a DataFrame with
all of these categories. Each category was nested in a team, which is
why there is indexing of numbers. All of this was in a nested JSON.
First there was multiple tables, and all there are multiple categories.
Then there is a table for each team and is assigned a different
number,then there are multiple categories of statistics, and then there
are own statistics and opponents’ statistics within those.

### Import necessary packages

``` python
import pandas as pd 
import requests
import json
from PIL import Image
import PIL
import io
```

``` python
import pandas as pd
import numpy as np
from plotnine import *
import io
import matplotlib.pyplot as plt
from PIL import Image
from urllib.parse import urlparse
import requests
from matplotlib.offsetbox import OffsetImage, AnnotationBbox
import urllib.request
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_samples, silhouette_score  # Silhouette metrics
from pandas.api.types import CategoricalDtype  # For ordered categories
```

### Request API

``` python
pd.set_option('display.max_columns', None)

r = requests.get("https://site.web.api.espn.com/apis/common/v3/sports/football/nfl/statistics/byteam?region=us&lang=en&contentorigin=espn&sort=opponent.passing.netYardsPerGame%3Adesc&limit=32")
```

### Naming JSON

``` python
nfl_json = r.json()
```

\### Getting each stat for Bengals

\#general stats var = nfl_json.get(‘categories’)\[0\]\[‘names’\] tots =
nfl_json.get(‘teams’)\[0\].get(‘categories’)\[0\]\[‘totals’\]

gen_df = pd.DataFrame(\[tots\], columns=var) gen_df.to_markdown()


    ### Own Defensive Interceptions
    ```{python}

    intercept = nfl_json.get('categories')[8]['names']

    tot_0 =nfl_json.get('teams')[0].get('categories')[16]['totals']

    int_df = pd.DataFrame([tot_0], columns = intercept)
    int_df.to_markdown()

### Opponent Passing

``` {python}
passing = nfl_json.get('categories')[1]['names']

tot_3 =nfl_json.get('teams')[0].get('categories')[3]['totals']

pass_df = pd.DataFrame([tot_3], columns = passing)
pass_df.to_markdown()
```

### Opponent Rushing

``` {python}

rushing = nfl_json.get('categories')[2]['names']

tot_5 = nfl_json.get('teams')[0].get('categories')[5]['totals']


rushing_df = pd.DataFrame([tot_5], columns = rushing)
rushing_df.to_markdown
```

### Opponent Recieving

``` {python}
recieving = nfl_json.get('categories')[3]['names']
tot_7 = nfl_json.get('teams')[0].get('categories')[7]['totals']

rec_df = pd.DataFrame([tot_7], columns=recieving)

rec_df.to_markdown()
```

### Combining DataFrames

``` {python}
new_list = [gen_df, int_df, pass_df, rushing_df, rec_df]

combined_df = pd.concat(new_list, axis = 1)

combined_df.to_markdown()
```

### Getting all teams’ statistics

I am using old varaibles from the Cincinatti Bengals’ statistics to
create a function to get each teams’ statistics. I created a DataFrame
for each statistic. I got the names of each statistic and then the
totals for each team. Then I stored the rows in a llist and the data in
the columns to create the final DataFrame.

``` {python}
rows = []

for x in range(32):
    team_name = nfl_json['teams'][x]['team']['displayName']

    var = nfl_json.get('categories')[0]['names']
    tots = nfl_json.get('teams')[x].get('categories')[0]['totals']

    intercept = nfl_json.get('categories')[8]['names']
    tot_0 =nfl_json.get('teams')[x].get('categories')[16]['totals']

    rushing = nfl_json.get('categories')[2]['names']
    tot_5 = nfl_json.get('teams')[x].get('categories')[5]['totals']

    recieving = nfl_json.get('categories')[3]['names']
    tot_7 = nfl_json.get('teams')[x].get('categories')[7]['totals']

    passing = nfl_json.get('categories')[1]['names']
    tot_3 =nfl_json.get('teams')[x].get('categories')[3]['totals']

    gen_df = pd.DataFrame([tots], columns=var)
    gen_df

    int_df = pd.DataFrame([tot_0], columns = intercept)
    int_df

    pass_df = pd.DataFrame([tot_3], columns = passing)
    pass_df

    rushing_df = pd.DataFrame([tot_5], columns = rushing)
    rushing_df

    rec_df = pd.DataFrame([tot_7], columns=recieving)
    rec_df

    row = [team_name] + tots + tot_0 + tot_3 + tot_5 + tot_7

    rows.append(row)


columns = ["Team"]+ var + intercept + passing + rushing + recieving

final_df = pd.DataFrame(rows, columns=columns)
```

``` {python}
final_df.to_markdown()
```

## Visualizations

In the following sections, I created visualizations, with the help of
one of my professors, Martin Barron. I used
“https://medium.com/@nazishjaveed164/create-a-quadrant-chart-using-python-a-visual-guide-to-data-insights-afd63dcb938c”
for help getting the quarants and dashed lines also. Seth Berry also
helped with debugging the visualizations.

### Pulling in logos

``` {python}
nfl_logo = pd.read_csv(r"~/Downloads/xnfl_logos.csv")
```

``` {python}
nfl_logo.to_markdown()
```

## Merging final DataFrame and logos

``` {python}
plot_dat = final_df.merge(nfl_logo, left_on="Team", right_on="team_name", how="left")
```

### Taking out duplicated columns

``` {python}
from PIL import Image
plot_dat = plot_dat.loc[:, ~plot_dat.columns.duplicated()] # had to delete some dulicate rows
plot_dat.to_markdown()
```

## Create function to load logo

``` {python}
import requests
from PIL import Image
def load_logo(path): 
    with requests.get(path) as resp:
        data = resp.content
    img = Image.open(io.BytesIO(data)).convert("RGBA")
    return img
```

### Passing Viz

#### Creating variables

``` {python}
df = plot_dat.copy()                        # Use a copy of merged data (offense + logos)
df = df[df["totalPoints"].notna() & df["completions"].notna()]  # Remove rows with missing coords

df["netPassingYardsPerGame"] = pd.to_numeric(df["netPassingYardsPerGame"], errors="coerce")
df["netYardsPerPassAttempt"] = pd.to_numeric(df["netYardsPerPassAttempt"], errors="coerce")

x = df["netPassingYardsPerGame"].to_numpy()                # X values
y = df["netYardsPerPassAttempt"].to_numpy()# Y values
paths = df["team_logo_espn"].to_list()               # Logo paths
labels = (df["Team"].astype(str).to_list())  # Set labels
```

### Loading the logos

``` {python}
img = load_logo(df['team_logo_espn'][0])

for i in range(len(df)):
    print(load_logo(df['team_logo_espn'][i]))

results: 'hide'
```

#### Plot

``` {python}
# Set parameters for dark mode
plt.rcParams["figure.figsize"] = [12, 8]    # Figure size
plt.rcParams["figure.facecolor"] = "#111111"  # Dark figure background
plt.rcParams["axes.facecolor"]   = "#111111"  # Dark axes background
plt.rcParams["savefig.facecolor"] = "#111111" # Match saved background


# Create figure/axes
fig, ax = plt.subplots()

#midpoint, median worked better
x_mid = np.mean(x)
y_mid = np.mean(y)

#Setting dashed quad lines
ax.axvline(x=x_mid, color="gray", linestyle="--", linewidth=1, zorder=0)
ax.axhline(y=y_mid, color="gray", linestyle="--", linewidth=1, zorder=0)

# Set spine colors (left/bottom visible, top/right hidden)
for spine in ["left", "bottom"]:
    ax.spines[spine].set_visible(True)
    ax.spines[spine].set_color("#DDDDDD")   # Light gray spines on dark bg
for spine in ["top", "right"]:
    ax.spines[spine].set_visible(False)

# Tick params (light ticks and labels)
ax.tick_params(colors="#DDDDDD", which="both")  # Tick color
ax.xaxis.label.set_color("#FFFFFF")             # X label color
ax.yaxis.label.set_color("#FFFFFF")             # Y label color
ax.title.set_color("#FFFFFF")                   # Title color

ax.scatter(x, y, alpha=0.25, s=12, zorder=1, color="#BBBBBB")  # Light gray points
# Add logos
for x0, y0, path, lab in zip(x, y, paths, labels):
    img = load_logo(path)                   # Try load logo
    if img is not None:
        if "Jets" in lab:
            zoom = 0.018
        else:
            zoom = 0.08
        # Add logo at data coordinates (adjust zoom for size)
        oi = OffsetImage(np.asarray(img), zoom=zoom)
        ab = AnnotationBbox(
            oi, (x0, y0),
            frameon=False,
            box_alignment=(0.5, 0.5),
            zorder=5
        )
        ax.add_artist(ab)
    else:
        # Fallback: label (light text on dark background)
        ax.text(
            x0, y0, lab,
            fontsize=6, ha="center", va="center",
            color="#FFFFFF", alpha=0.9, zorder=5
        )

# Labels and title (light colors for dark mode)
ax.set_title("Opponent Passing Yards per Game vs Opponent Yards Per Pass Attempt", fontsize=18, color="#FFFFFF")
ax.set_xlabel("Opponent Passing Yards per Game", fontsize=12, color="#FFFFFF")
ax.set_ylabel("Opponent Average Yards per Pass Attempt", fontsize=12, color="#FFFFFF")

# Remove grid for a clean look on dark background
ax.grid(False)

# Generate plot
plt.show()
```

### Recieving Viz

#### Creating Variables

``` {python}
df = plot_dat.copy()                        # Use a copy of merged data (offense + logos)
df = df[df["totalPoints"].notna() & df["completions"].notna()]  # Remove rows with missing coords

df["receivingYardsPerGame"] = pd.to_numeric(df["receivingYardsPerGame"], errors="coerce")
df["yardsPerReception"] = pd.to_numeric(df["yardsPerReception"], errors="coerce")

x = df["receivingYardsPerGame"].to_numpy()                # X values
y = df["yardsPerReception"].to_numpy()# Y values
paths = df["team_logo_espn"].to_list()               # Logo paths
labels = (df["Team"].astype(str).to_list())  # Set labels
```

#### Plot

``` {python}
# Set parameters for dark mode
plt.rcParams["figure.figsize"] = [12, 8]    # Figure size
plt.rcParams["figure.facecolor"] = "#111111"  # Dark figure background
plt.rcParams["axes.facecolor"]   = "#111111"  # Dark axes background
plt.rcParams["savefig.facecolor"] = "#111111" # Match saved background


# Create figure/axes
fig, ax = plt.subplots()

x_mid = np.mean(x)
y_mid = np.mean(y)

ax.axvline(x=x_mid, color="gray", linestyle="--", linewidth=1, zorder=0)
ax.axhline(y=y_mid, color="gray", linestyle="--", linewidth=1, zorder=0)

# Set spine colors (left/bottom visible, top/right hidden)
for spine in ["left", "bottom"]:
    ax.spines[spine].set_visible(True)
    ax.spines[spine].set_color("#DDDDDD")   # Light gray spines on dark bg
for spine in ["top", "right"]:
    ax.spines[spine].set_visible(False)

# Tick params (light ticks and labels)
ax.tick_params(colors="#DDDDDD", which="both")  # Tick color
ax.xaxis.label.set_color("#FFFFFF")             # X label color
ax.yaxis.label.set_color("#FFFFFF")             # Y label color
ax.title.set_color("#FFFFFF")                   # Title color

ax.scatter(x, y, alpha=0.25, s=12, zorder=1, color="#BBBBBB")  # Light gray points
# Add logos
for x0, y0, path, lab in zip(x, y, paths, labels):
    img = load_logo(path)                   # Try load logo
    if img is not None:
        if "Jets" in lab:
            zoom = 0.018
        else:
            zoom = 0.08
        # Add logo at data coordinates (adjust zoom for size)
        oi = OffsetImage(np.asarray(img), zoom=zoom)
        ab = AnnotationBbox(
            oi, (x0, y0),
            frameon=False,
            box_alignment=(0.5, 0.5),
            zorder=5
        )
        ax.add_artist(ab)
    else:
        # Fallback: label (light text on dark background)
        ax.text(
            x0, y0, lab,
            fontsize=6, ha="center", va="center",
            color="#FFFFFF", alpha=0.9, zorder=5
        )

# Labels and title (light colors for dark mode)
ax.set_title("Opponent Receiving Yards Per Game vs Yards Per Reception", fontsize=18, color="#FFFFFF")
ax.set_xlabel("Opponent Receiving Yards Per Game", fontsize=12, color="#FFFFFF")
ax.set_ylabel("Opponent Yards per Reception", fontsize=12, color="#FFFFFF")

# Remove grid for a clean look on dark background
ax.grid(False)

# Generate plot
plt.show()
```

### Rushing Viz

#### Creating Variables

``` {python}
df = plot_dat.copy() 
                       # Use a copy of merged data (offense + logos)
df = df[df["totalPoints"].notna() & df["completions"].notna()]  # Remove rows with missing coords

df["rushingYardsPerGame"] = pd.to_numeric(df["rushingYardsPerGame"], errors="coerce")
df["yardsPerRushAttempt"] = pd.to_numeric(df["yardsPerRushAttempt"], errors="coerce")

x = df["rushingYardsPerGame"].to_numpy()                # X values
y = df["yardsPerRushAttempt"].to_numpy()# Y values
paths = df["team_logo_espn"].to_list()               # Logo paths
labels = (df["Team"].astype(str).to_list())  # Set labels
```

#### Plot

``` {python}
# Set parameters for dark mode
plt.rcParams["figure.figsize"] = [12, 8]    # Figure size
plt.rcParams["figure.facecolor"] = "#111111"  # Dark figure background
plt.rcParams["axes.facecolor"]   = "#111111"  # Dark axes background
plt.rcParams["savefig.facecolor"] = "#111111" # Match saved background


# Create figure/axes
fig, ax = plt.subplots()

x_mid = np.mean(x)
y_mid = np.mean(y)

ax.axvline(x=x_mid, color="gray", linestyle="--", linewidth=1, zorder=0)
ax.axhline(y=y_mid, color="gray", linestyle="--", linewidth=1, zorder=0)

# Set spine colors (left/bottom visible, top/right hidden)
for spine in ["left", "bottom"]:
    ax.spines[spine].set_visible(True)
    ax.spines[spine].set_color("#DDDDDD")   # Light gray spines on dark bg
for spine in ["top", "right"]:
    ax.spines[spine].set_visible(False)

# Tick params (light ticks and labels)
ax.tick_params(colors="#DDDDDD", which="both")  # Tick color
ax.xaxis.label.set_color("#FFFFFF")             # X label color
ax.yaxis.label.set_color("#FFFFFF")             # Y label color
ax.title.set_color("#FFFFFF")                   # Title color

ax.scatter(x, y, alpha=0.25, s=12, zorder=1, color="#BBBBBB")  # Light gray points
# Add logos
for x0, y0, path, lab in zip(x, y, paths, labels):
    img = load_logo(path)                   # Try load logo
    if img is not None:
        if "Jets" in lab:
            zoom = 0.018
        else:
            zoom = 0.08
        # Add logo at data coordinates (adjust zoom for size)
        oi = OffsetImage(np.asarray(img), zoom=zoom)
        ab = AnnotationBbox(
            oi, (x0, y0),
            frameon=False,
            box_alignment=(0.5, 0.5),
            zorder=5
        )
        ax.add_artist(ab)
    else:
        # Fallback: label (light text on dark background)
        ax.text(
            x0, y0, lab,
            fontsize=6, ha="center", va="center",
            color="#FFFFFF", alpha=0.9, zorder=5
        )

# Labels and title (light colors for dark mode)
ax.set_title("Opponent Rushing Yards Per Game vs Yards Per Rush", fontsize=18, color="#FFFFFF")
ax.set_xlabel("Opponent Rushing Yards Per Game", fontsize=12, color="#FFFFFF")
ax.set_ylabel("Opponent Yards per Rush", fontsize=12, color="#FFFFFF")

# Remove grid for a clean look on dark background
ax.grid(False)

# Generate plot
plt.show()
```
