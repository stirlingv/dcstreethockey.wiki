### Total Year Stats
```sql
SELECT leagues_season.year, leagues_season.season_type, leagues_division.division, leagues_team.team_name, leagues_player.first_name, leagues_player.last_name,  
SUM(leagues_stat.goals) as totalgoals, 
SUM(leagues_stat.assists) as totalassists,
SUM(leagues_stat.goals_against) as totalgoalsagainst,
SUM(leagues_stat.empty_net) as totalemptynet
FROM leagues_team, leagues_season, leagues_stat, leagues_player, leagues_division 
WHERE leagues_team.division_id=leagues_division.id AND 
leagues_stat.player_id=leagues_player.id AND 
leagues_stat.team_id=leagues_team.id AND
leagues_team.season_id=leagues_season.id AND 
leagues_season.year=2019
GROUP BY leagues_division.division, leagues_team.team_name, leagues_player.first_name, leagues_player.last_name, leagues_stat.player_id, leagues_team.season_id, leagues_season.year, leagues_season.season_type
ORDER BY leagues_player.last_name, leagues_player.first_name;```