# Exam 1 - Take home


**STA 199 - Fall 2025**

------------------------------------------------------------------------

**Any potential violation of Duke’s policy on academic integrity will be
reported to the Office of Student Conduct & Community Standards. All
work on this exam must be your own.**

1.  You have until 12 pm on Saturday, October 4, to complete the take-home
    portion of your exam. Submit your work by pushing your answers to
    your GitHub repo as well as uploading your PDF to Gradescope by the
    deadline.

2.  You are allowed to use any resources you want, except for other
    humans, during the take-home exam. If you use online resources for
    code snippets or inspiration, make sure to cite them, e.g., “Code
    from StackOverflow: `link to post on StackOverflow`”. The use of AI
    tools is allowed for code (and must be cited with the name of the
    tool, prompt, and link to chat transcript) and not allowed for
    narrative.

3.  You can only ask clarification questions as private questions on Ed
    Discussion during the exam. Not to each other, not to another
    friend, and not to the TAs.

4.  As usual with all course assignments, code smell and style,
    readability, indentation, organization, etc., as well as your Git
    workflow matters.

5.  Make sure your figures are sized appropriately.

6.  The take-home portion of the exam is scored out of 20 points.

7.  Write clearly. Short answers are best!

Good luck!

------------------------------------------------------------------------

The [NBA Draft Combine](https://en.wikipedia.org/wiki/NBA_draft_combine)
is a multiple day event that takes place every May before the NBA draft
in June. At the combine, college basketball players take medical tests,
are interviewed, perform various athletic tests and shooting drills, and
play in five-on-five drills for an audience of National Basketball
Association (NBA) coaches, general managers, and scouts. How an athlete
measures and performs during the combine can affect perception, draft
status, salary, and the player’s future career. These stats are posted
annually at <https://www.nba.com/stats/draft/combine-anthro>, which is
where the data you’ll be using comes from.

In addition to the [**tidyverse**](https://www.tidyverse.org/packages)
package, you will also need the
[**readxl**](https://readxl.tidyverse.org/) and the
[**janitor**](https://sfirke.github.io/janitor/) packages. Your analysis
must use these packages.

``` r
library(tidyverse)
library(readxl)
library(janitor)
```

The data are stored in two sheets of a single Excel file called
`nba-draft-combine-2526.xlsx`, which is in your `data` folder. The two
sheets and their contents are as follows:

**Sheet 1: `2025 Draft Player Stats`**

Player names, positions, and anthropometric measurements (i.e.,
measurements of the player’s body dimensions and shape), and strength
and agility statistics.

- position: If you’re curious, you can read more about baseketball
  positions [on
  Wikipedia](https://en.wikipedia.org/wiki/Basketball_positions).
  However, you don’t need to know anything about basketball to
  successfully complete the exam. Possible positions are:

  - C: Center
  - PF: Power Forward
  - PG: Point Guard
  - SF: Small Forward
  - SG: Shooting Guard

  If a player has multiple positions, both are recorded, e.g., “SF-PF”
  for Small Forward/Power Forward.

- hand length (in inches)

- hand width (in inches)

- height without shoes (in feet and inches, e.g., 8’ 10.50’’ = 8 feet
  10.5 inches)

- height with shoes (in feet and inches)

- standing reach (in feet and inches)

- weight (in pounds)

- wingspan (in feet and inches)

- lane agility time (in seconds, lower the better)

- shuttle run (in seconds, lower the better)

- three quarter sprint (in seconds, lower the better)

- standing vertical leap (in inches, higher the better)

- max vertical leap (in inches, higher the better)

- max bench press (number of repetitions of 185 pounds)

**Sheet 2: `2025 Draft Picks`**

Player names and draft information:

- team drafted to
- prior affiliation (e.g. undergraduate institution)
- draft year (all 2025 in this case)
- round number - which round they were drafted in; 1 for first round
  pick, 2 for second round pick.
- round pick - within a round, order in which a player was picked; 1 to
  30
- overall - overall order in which a player was drafted; 1 to 59

## Question 1 - Import and inspect (6 points)

### Part a.

Using only the packages mentioned above, read each of the sheets in and
save them as two separate data frames in R. Then, display the first ten
rows and any columns that fit on the page.

**Requirements:**

- Extraneous rows on top of the sheet(s) should be excluded.

- All variable names should use `snake_case` (lowercase, with
  underscores instead of spaces).

- All missing values should be coded as `NA`.

  **Note:** For full credit on this question, you can only use the
  `read_excel()` and `clean_names()` functions. If you’re unable to
  achieve the goals listed above with just these two functions, you can
  still get partial credit by using other functions to clean the data
  after reading it in.

### Part b.

Find the mismatches between the two data frames:

- Determine which, if any, players are in the stats data frame but not
  in the picks data frame. These are the players who participated in the
  combine but were not picked in the draft. Display your output.

- Determine which, if any, players are in the picks data frame but not
  in the stats data frame. These are the players who were picked in the
  draft but we do not have stats for. Display your output.

In a single sentence, briefly summarize the number of each type of
mismatch.

## Question 2 - Summarize (8 points)

### Part a.

In a single pipeline, create a data frame that summarizes the mean
weight (in pounds) for players in each position.

**Requirements:**

- Players with missing position information should be excluded.
- Resulting data frame should have three columns: `pos` (position), `n`
  (number of players), `mean_weight` (average weight in pounds), and
  `median_weight` (median weight in pounds).
- Resulting data frame should have seven rows.
- Results should be displayed in descending order of mean weight.

### Part b.

First, determine which type of plot would be appropriate and useful for
exploring the relationship between player weights and positions and
write a one-sentence justification for why you think this type of plot
is appropriate and useful. Then, create the visualization you selected,
making sure to employ good visualization practices.

### Part c.

Briefly, at most 3 sentences, describe your findings about the
relationship between weights and positions of NBA players based on your
results from parts (a) and (b).

## Question 3 - Recreate (6 points)

Recreate the following visualization of players, highlighting the five
players from Duke University who were picked in the 2025 NBA Draft.
Then, improve it by giving it a title and better axis labels.

**Requirements:**

- The plot should only include players that are in both data frames and
  have non-missing values for both weight and three-quarter sprint time.
- Players from Duke should be colored in Duke blue (the HEX code for
  this color is `#00539B`) and players not from Duke should be light
  gray (the name for this color is `gray50`).
- Players from Duke should be labeled with their names and the labels
  should not overlap with their points, though they can overlap with
  non-Duke players’ points and they do not have to be in the exact same
  position as the labels shown in the plot below.
- Use `theme_minimal()` for the plot theme.

![](images/plot-to-recreate.png)

**Tips:**

- First, make the scatterplot, without colors or text
  labels/annotations.
- Then, add the colors for the Duke players.
- Then, work on your improvements (title and axis labels).
- As a final stretch goal, add the player names – the player names are
  not worth too many points so if you feel like you feel like you’re
  spending too much time on them, finish the rest of your exam first,
  and then revisit this task.
