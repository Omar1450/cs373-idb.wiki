## Model Design

We have three models of data, this may change as development progresses

[Summoner and Team Models](https://github.com/Omar1450/cs373-idb/blob/dev/summoner_team_models.png)

[Champion Model](https://github.com/Omar1450/cs373-idb/blob/dev/champions.png)

## Relationships

![](http://www.yuml.me/328b7bd6)

Summoner has a many-to-many relationship with Team because a summoner can be on multiple teams and a team can have multiple summoners.

Summoner has a many-to-many relationship with Champion because a summoner can play as many champions in many matches and a champion can be played by any summoner.

## models.py

In models.py, we created two bi-directional association tables for the two many-to-many relationships. The relationship between summoner and championship required an association table because we also have to keep track of the mastery score a summoner has with a specific champion (how much/well a summoner can play that champion). The relationship between summoner and team didn’t necessarily require an association table, but we thought to keep it simple and consistent, so we also implemented a bi-directional association table for this relationship as well.