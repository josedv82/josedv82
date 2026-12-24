### Jose Fernandez

VP, Performance and Technology at Blue Crow Sports Group. Previously Head of Sport Science for the Houston Astros.

I work on performance systems: how coaching, data and operations fit together so staff can make better decisions. Most of the public code here is side work, separate from my job. A lot of it is about the NBA schedule, because it is a clean public example of a hard problem: travel, rest and fixture density, and what they do to teams and players.

More about me, and the essays, at [josedv82.github.io](https://josedv82.github.io/).

#### NBA schedule suite

These repos connect to each other. One package does the maths, an API serves it, and the apps and model sit on top.

* [Road Trip Report](https://josedv82.github.io/road-trip-report/) ([repo](https://github.com/josedv82/road-trip-report)): pick a team and a window and see the stretch: games, travel, time zones, rest, the hard spots, league context and every player. It describes the schedule. It does not predict anything.
* [airball](https://github.com/josedv82/airball): the R package underneath. Travel, time zones, rest, density and injury listings for every NBA team and player, one row per team-game.
* [airball_api](https://github.com/josedv82/airball_api) ([live API](https://airball-api.onrender.com/v1/health)): the same numbers over HTTP as JSON, for people who do not run R.
* [NBA Game Density App](https://josedv82.github.io/NBA-Game-Density-App/web/) ([repo](https://github.com/josedv82/NBA-Game-Density-App)): explore how dense a team's schedule gets, with opponent comparison and a season view. The original Shiny version is in the repo.
* [NBA Schedule XGBoost Classifier](https://josedv82.github.io/NBA_Schedule_XGBoost_Classifier/) ([repo](https://github.com/josedv82/NBA_Schedule_XGBoost_Classifier)): how much can the schedule explain about who wins? On its own, barely more than a coin flip. Team strength does most of the work, and who is unavailable adds a real improvement. The site shows the numbers honestly, including the held-out season.
* [nba_schedule_meta_display](https://github.com/josedv82/nba_schedule_meta_display): the same schedule metrics in a small display format for Meta glasses.

#### Other R packages and resources

* [matuR](https://github.com/josedv82/matuR): calculate and plot athlete maturation and bio-banding metrics. On CRAN.
* [bdgramR](https://github.com/josedv82/bdgramR): human body diagram coordinates and ggplot2 extensions in R, for reporting things like soreness or activation by muscle group.
* [public_sport_science_datasets](https://github.com/josedv82/public_sport_science_datasets): a compilation of publicly available datasets for sport science projects.
* [shinyAMS-resources](https://github.com/josedv82/shinyAMS-resources): resources for sport scientists building athlete management tools in Shiny.

#### Older apps

* [NBA EPV Dashboard](https://josedv.shinyapps.io/EPV_NBA_Dashboard/) ([repo](https://github.com/josedv82/EPV_NBA_Dashboard)): a conceptual dashboard for Expected Possession Value in basketball, laid out like a stock trading app.
* [Basketball Event Tracker](https://josedv.shinyapps.io/bball_event_tracker/) ([repo](https://github.com/josedv82/basketball_event_tracker)): plot basketball events on a court and export the dataset with coordinates.

<details>
  <summary><strong>Research</strong></summary>
<p>

* Martinez J., Subirana I., **Fernández J.**, Cortés J., Silva R. M., Casals M. (2025). `R Shiny Web Applications in the Sports Field: A Scoping Review.` Statistica & Applicazione. [Link](https://www.vitaepensiero.it/scheda-articolo_digital/marti-casals-jordi-cortes-jose-fernandez/r-shiny-web-applications-in-the-sports-fielda-scoping-review-999999_000055-399683.html)

* Casals M., **Fernández J.**, Martínez V., Lopez M., Langohr K., & Cortés J. (2023). `A systematic review of sport-related packages within the R CRAN repository.` International Journal of Sports Science & Coaching, 18(2), 621–629. [Link](https://www.researchgate.net/publication/365360566_A_systematic_review_of_sport-related_packages_within_the_R_CRAN_repository)

* Torres-Ronda L., Gámez I., Robertson S., **Fernández J.** (2022). `Epidemiology and injury trends in the National Basketball Association: Pre- and per-COVID-19 (2017–2021).` PLoS ONE 17(2): e0263354. [Link](https://www.researchgate.net/publication/358509512_Epidemiology_and_injury_trends_in_the_National_Basketball_Association_Pre-and_per-_COVID-19_2017-2021)

* Schelling X., **Fernández, Jose**, Ward P., Fernández, Javier, Robertson S. (2021). `Decision Support System Applications for Scheduling in Professional Team Sport. The Team's Perspective.` Frontiers in Sports and Active Living, 3:678489. [Link](https://www.researchgate.net/publication/351370895_Decision_Support_System_Applications_for_Scheduling_in_Professional_Team_Sport_The_Team's_Perspective)

* Cohan A., Schuster J., **Fernández J.** (2021). `A Deep Learning Approach to Injury Forecasting in NBA Basketball.` Journal of Sports Analytics. [Link](https://www.researchgate.net/publication/353143908_A_deep_learning_approach_to_injury_forecasting_in_NBA_basketball)

* Schuster J., **Fernández J.** (2021). `Hiding in plain sight: schedule density and travel influence on NBA game outcomes.` [Link](https://www.researchgate.net/publication/357856729_Hiding_in_plain_sight_schedule_density_and_travel_influence_on_NBA_game_outcomes)

</p>
</details>
