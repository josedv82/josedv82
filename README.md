### Jose Fernandez

Most of the public code here is side work, separate from my job. A lot of it is about the NBA schedule, because it is a clean public example of a hard problem: travel, rest and fixture density and how it can affect teams and players.

Start here: [NBA Schedule Density](https://josedv82.github.io/NBA-Game-Density-App/web/), the app, or [What is the impact of a Back-to-Back in the next game in the NBA?](https://josedv82.github.io/NBA-Back-To-Back-Impact/), the story version. You can also follow the work on X at [@the_hidden_game](https://x.com/the_hidden_game).

#### NBA schedule suite

These repos connect to each other. One package does the maths, an API serves it, and the app sits on top. The idea is to show and example of data sourcing and cleaning, serving it through an API, analysis and visualization and now also, consume it through AI, or even alternative devices like the Ray-Ban Meta glasses.

* [NBA Schedule Density](https://josedv82.github.io/NBA-Game-Density-App/web/) ([repo](https://github.com/josedv82/NBA-Game-Density-App)): the one app. How dense a team's schedule gets, opponent comparison, players and injury listings, Team, Next stretch, Tired and Fresh tags, Schedule luck, Just back and Win chance for each team's next game.
* [What is the impact of a Back-to-Back in the next game in the NBA?](https://josedv82.github.io/NBA-Back-To-Back-Impact/) ([repo](https://github.com/josedv82/NBA-Back-To-Back-Impact)): a scrolling story that explains the results of an analysis over more than 9,000 games, looking at what back-to-backs do to game outcomes and injury risk.
* [airball-mcp](https://airball-mcp.vercel.app/) ([repo](https://github.com/josedv82/airball-mcp)): ask Claude or another AI questions about the NBA schedule and get answers from the same numbers as the app.
* [airball](https://github.com/josedv82/airball): the R package underneath. Travel, time zones, rest, density and injury listings for every NBA team and player, one row per team-game.
* [airball_api](https://github.com/josedv82/airball_api) ([live API](https://airball-api.onrender.com/v1/health)): the same numbers over HTTP as JSON, for people who do not run R.
* [NBA Schedule XGBoost Classifier](https://github.com/josedv82/NBA_Schedule_XGBoost_Classifier): the win-chance model behind the app. How much can the schedule explain about who wins? On its own, barely more than a coin flip. Team strength does most of the work, and who is unavailable adds a real improvement.
* [nba_schedule_meta_display](https://github.com/josedv82/nba_schedule_meta_display): the same schedule metrics in a small display format for Meta glasses.

#### Other R packages and resources

* [matuR](https://github.com/josedv82/matuR): calculate and plot athlete maturation and bio-banding metrics. On CRAN.
* [bdgramR](https://github.com/josedv82/bdgramR): human body diagram coordinates and ggplot2 extensions in R, for reporting things like soreness or activation by muscle group.

#### Research collaborations

* Martinez J., Subirana I., **Fernández J.**, Cortés J., Silva R. M., Casals M. (2025). `R Shiny Web Applications in the Sports Field: A Scoping Review.` Statistica & Applicazione. [Link](https://www.vitaepensiero.it/scheda-articolo_digital/marti-casals-jordi-cortes-jose-fernandez/r-shiny-web-applications-in-the-sports-fielda-scoping-review-999999_000055-399683.html)

* Casals M., **Fernández J.**, Martínez V., Lopez M., Langohr K., & Cortés J. (2023). `A systematic review of sport-related packages within the R CRAN repository.` International Journal of Sports Science & Coaching, 18(2), 621–629. [Link](https://www.researchgate.net/publication/365360566_A_systematic_review_of_sport-related_packages_within_the_R_CRAN_repository)

* Torres-Ronda L., Gámez I., Robertson S., **Fernández J.** (2022). `Epidemiology and injury trends in the National Basketball Association: Pre- and per-COVID-19 (2017–2021).` PLoS ONE 17(2): e0263354. [DOI](https://doi.org/10.1371/journal.pone.0263354)

* Schelling X., **Fernández, Jose**, Ward P., Fernández, Javier, Robertson S. (2021). `Decision Support System Applications for Scheduling in Professional Team Sport. The Team's Perspective.` Frontiers in Sports and Active Living, 3:678489. [DOI](https://doi.org/10.3389/fspor.2021.678489)

* Cohan A., Schuster J., **Fernández J.** (2021). `A Deep Learning Approach to Injury Forecasting in NBA Basketball.` Journal of Sports Analytics. [Link](https://www.researchgate.net/publication/353143908_A_deep_learning_approach_to_injury_forecasting_in_NBA_basketball)

* Schuster J., **Fernández J.** (2021). `Hiding in plain sight: schedule density and travel influence on NBA game outcomes.` [Link](https://www.researchgate.net/publication/357856729_Hiding_in_plain_sight_schedule_density_and_travel_influence_on_NBA_game_outcomes)
