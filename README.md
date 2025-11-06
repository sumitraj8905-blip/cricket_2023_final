# cricket_2023_final

CREATE DATABASE wc2023_final;
USE wc2023_final;

CREATE TABLE teams (
team_id INT PRIMARY KEY,
team_name VARCHAR (50)
);

CREATE TABLE players (
player_id INT PRIMARY KEY,
player_name VARCHAR (50),
team_id INT,
role VARCHAR(20),
FOREIGN KEY (team_id) REFERENCES teams(team_id)
);

CREATE TABLE matches (
match_id INT PRIMARY KEY,
match_date DATE,
team1_id INT,
team2_id INT,
venue VARCHAR(100),
result VARCHAR(200)
);

CREATE TABLE batting_stats (
match_id INT,
innings INT,
player_id INT,
runs INT,
balls INT,
fours INT,
sixes INT,
dismissal VARCHAR(100),
PRIMARY KEY (match_id, innings, player_id)
);

CREATE TABLE bowling_stats (
match_id INT,
innings INT,
player_id INT,
overs DECIMAL(4,1),
maiden INT,
runs_conceded INT,
wickets INT,
PRIMARY KEY (match_id, innings, player_id)
);

INSERT INTO teams 
VALUES
(1, 'INDIA'),
(2, 'AUSTRALIA');

INSERT INTO players
VALUES
(1, 'Rohit', 1, 'Batsman'),
(2, 'Gill', 1, 'Batsman'),
(3, 'Virat', 1, 'Batsman'),
(4, 'Iyer', 1, 'Batsman'),
(5, 'Rahul', 1, 'Batsman'),
(6, 'SKY', 1, 'Batsman'),
(7, 'Jadeja', 1, 'Allrounder'),
(8, 'Kuldeep', 1, 'Bowler'),
(9, 'Bumrah', 1, 'Bowler'),
(10, 'Shami', 1, 'Bowler'),
(11, 'Siraj', 1, 'Bowler');

INSERT INTO players VALUES
(12, 'David Warner', 2, 'Batsman'),
(13, 'Travis Head', 2, 'Batsman'),
(14, 'Mitchell Marsh', 2, 'Batsman'),
(15, 'Steve Smith', 2, 'Batsman'),
(16, 'Marnus Labuschagne', 2, 'Batsman'),
(17, 'Glenn Maxwell', 2, 'All Rounder'),
(18, 'Josh Inglis', 2, 'Wicket Keeper'),
(19, 'Mitchell Starc', 2, 'Bowler'),
(20, 'Pat Cummins', 2, 'Bowler'),
(21, 'Adam Zampa', 2, 'Bowler'),
(22, 'Josh Hazlewood', 2, 'Bowler');

INSERT INTO matches
VALUES
(2001, '23-11-19', 1, 2, 'Modi stadium', 
'AUSTRALIA won by 6 wickets');

INSERT INTO batting_stats VALUES
(2001, 1, 1, 47, 31, 4, 3, 'c Head b Maxwell'),
(2001, 1, 2, 4, 7, 0, 0, 'c Inglis b Starc'),
(2001, 1, 3, 54, 63, 4, 0, 'b Cummins'),
(2001, 1, 4, 4, 3, 1, 0, 'c Inglis b Starc'),
(2001, 1, 5, 66, 107, 1, 0, 'c Inglis b Starc'),
(2001, 1, 6, 18, 28, 1, 0, 'c Labuschagne b Hazlewood'),
(2001, 1, 7, 9, 22, 0, 0, 'lbw b Hazlewood'),
(2001, 1, 8, 10, 18, 0, 0, 'c Inglis b Cummins'),
(2001, 1, 9, 1, 8, 0, 0, 'c Inglis b Starc'),
(2001, 1, 10, 6, 10, 1, 0, 'c Cummins b Hazlewood'),
(2001, 1, 11, 0, 1, 0, 0, 'not out');

INSERT INTO bowling_stats VALUES
(2001, 1, 19, 10.0, 1, 55, 3),
(2001, 1, 22, 10.0, 1, 60, 2),
(2001, 1, 20, 10.0, 2, 34, 2),
(2001, 1, 21, 10.0, 0, 44, 0),
(2001, 1, 17, 10.0, 0, 35, 1);

INSERT INTO batting_stats VALUES
(2001, 2, 12, 7, 9, 1, 0, 'c Kohli b Bumrah'),
(2001, 2, 13, 137, 120, 15, 4, 'c Gill b Siraj'),
(2001, 2, 14, 15, 15, 3, 0, 'b Bumrah'),
(2001, 2, 15, 4, 9, 0, 0, 'lbw b Shami'),
(2001, 2, 16, 58, 110, 4, 0, 'not out'),
(2001, 2, 17, 2, 5, 0, 0, 'not out');

INSERT INTO bowling_stats VALUES
(2001, 2, 9, 9.0, 0, 43, 1),
(2001, 2, 11, 6.0, 0, 34, 0),
(2001, 2, 10, 7.0, 0, 47, 1),
(2001, 2, 7, 10.0, 0, 43, 0),
(2001, 2, 8, 10.0, 0, 56, 0);

SELECT p.player_name, runs, balls, fours, sixes, dismissal
FROM batting_stats b
JOIN players p ON b.player_id = p.player_id
WHERE match_id = 2001 AND innings = 1;


SELECT p.player_name, runs, balls, fours, sixes, dismissal
FROM batting_stats b
JOIN players p ON b.player_id = p.player_id
WHERE match_id = 2001 AND innings = 2;

SELECT p.player_name, runs
FROM batting_stats b
JOIN players p ON p.player_id = b.player_id
WHERE match_id = 2001
ORDER BY runs DESC
LIMIT 1;

SELECT p.player_name, wickets
FROM bowling_stats bw
JOIN players p ON p.player_id = bw.player_id
WHERE match_id = 2001
ORDER BY wickets DESC
LIMIT 1;











