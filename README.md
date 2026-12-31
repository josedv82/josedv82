# Jose Fernandez

I build things with sports data. A lot of it is about the NBA schedule, because it is a clean public example of a hard problem: how travel, rest and busy stretches affect teams and players.

I post about the work on X at [@the_hidden_game](https://x.com/the_hidden_game).

## Start here

<table>
<tr>
<td width="50%" valign="top">
<a href="https://josedv82.github.io/NBA-Game-Density-App/web/"><img src="https://raw.githubusercontent.com/josedv82/NBA-Game-Density-App/HEAD/web/share.PNG" width="100%" alt="NBA Schedule Density: rest, travel and win chance for all 30 teams" /></a>
<br /><b><a href="https://josedv82.github.io/NBA-Game-Density-App/web/">Open the app</a></b> · <a href="https://github.com/josedv82/NBA-Game-Density-App">code</a>
<br />See how hard any team's schedule gets, who is out, and who is likely to win the next game.
</td>
<td width="50%" valign="top">
<a href="https://josedv82.github.io/NBA-Back-To-Back-Impact/"><img src="https://raw.githubusercontent.com/josedv82/NBA-Back-To-Back-Impact/HEAD/page/share.JPG" width="100%" alt="Was it tired legs? Detroit lost by 27, the night after another game. How much of that was the back-to-back?" /></a>
<br /><b><a href="https://josedv82.github.io/NBA-Back-To-Back-Impact/">Read the story</a></b> · <a href="https://github.com/josedv82/NBA-Back-To-Back-Impact">code</a>
<br />What a back-to-back really costs a team, from more than 9,000 games.
</td>
</tr>
</table>

## What's underneath

The app and the story run on the same numbers, and you can use them too.

* [**airball**](https://github.com/josedv82/airball): The R package that does the maths: travel, time zones, rest, density and injuries for every team and player.
* [**airball_api**](https://github.com/josedv82/airball_api): The same numbers as JSON, if you don't use R.
* [**airball-mcp**](https://github.com/josedv82/airball-mcp): Ask Claude or another AI about the schedule. [Set it up](https://airball-mcp.vercel.app/).
* [**Win-chance model**](https://github.com/josedv82/NBA_Schedule_XGBoost_Classifier): How much does the schedule explain about who wins? On its own, barely more than a coin flip.
* [**Meta glasses display**](https://github.com/josedv82/nba_schedule_meta_display): Your team's next game, in your glasses.

## Other R packages

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/josedv82/matuR"><img src="https://raw.githubusercontent.com/josedv82/matuR/HEAD/man/images/banner.png" width="100%" alt="matuR: athlete maturation and biobanding in R" /></a>
<br /><b><a href="https://github.com/josedv82/matuR">matuR</a></b>: athlete maturation and bio-banding. On CRAN.
</td>
<td width="50%" valign="top">
<a href="https://github.com/josedv82/bdgramR"><img src="https://raw.githubusercontent.com/josedv82/bdgramR/HEAD/man/images/banner.png" width="100%" alt="bdgramR: human body diagrams for R and ggplot2" /></a>
<br /><b><a href="https://github.com/josedv82/bdgramR">bdgramR</a></b>: body diagrams for ggplot2, for things like soreness by muscle group.
</td>
</tr>
</table>

## Research

Papers I've worked on with others.

* [R Shiny web applications in the sports field: a scoping review](https://www.vitaepensiero.it/scheda-articolo_digital/marti-casals-jordi-cortes-jose-fernandez/r-shiny-web-applications-in-the-sports-fielda-scoping-review-999999_000055-399683.html), *Statistica & Applicazioni* (2025)
* [A systematic review of sport-related packages within the R CRAN repository](https://www.researchgate.net/publication/365360566_A_systematic_review_of_sport-related_packages_within_the_R_CRAN_repository), *International Journal of Sports Science & Coaching* (2023)
* [Epidemiology and injury trends in the NBA: pre- and per-COVID-19 (2017–2021)](https://doi.org/10.1371/journal.pone.0263354), *PLoS ONE* (2022)
* [Decision support system applications for scheduling in professional team sport](https://doi.org/10.3389/fspor.2021.678489), *Frontiers in Sports and Active Living* (2021)
* [A deep learning approach to injury forecasting in NBA basketball](https://www.researchgate.net/publication/353143908_A_deep_learning_approach_to_injury_forecasting_in_NBA_basketball), *Journal of Sports Analytics* (2021)
* [Hiding in plain sight: schedule density and travel influence on NBA game outcomes](https://www.researchgate.net/publication/357856729_Hiding_in_plain_sight_schedule_density_and_travel_influence_on_NBA_game_outcomes) (2021)
