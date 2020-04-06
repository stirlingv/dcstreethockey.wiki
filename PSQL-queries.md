### Total Year Stats
```sql
select leagues_season.year, leagues_season.season_type, leagues_division.division, leagues_team.team_name, leagues_player.first_name, leagues_player.last_name,  
sum(leagues_stat.goals) as totalgoals, 
sum(leagues_stat.assists) as totalassists,
sum(leagues_stat.goals_against) as totalgoalsagainst,
sum(leagues_stat.empty_net) as totalemptynet
from leagues_team, leagues_season, leagues_stat, leagues_player, leagues_division 
where leagues_team.division_id=leagues_division.id and 
leagues_stat.player_id=leagues_player.id and 
leagues_stat.team_id=leagues_team.id and
leagues_team.season_id=leagues_season.id and 
leagues_season.year=2019
Group by leagues_division.division, leagues_team.team_name, leagues_player.first_name, leagues_player.last_name, leagues_stat.player_id, leagues_team.season_id, leagues_season.year, leagues_season.season_type
Order by leagues_player.last_name, leagues_player.first_name;```