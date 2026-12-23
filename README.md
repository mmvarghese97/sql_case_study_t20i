# sql_case_study_t20i
T20 International Cricket 2024: SQL Case Study

Analysis of 122 men's T20 international matches played between 11 January and 16 November 2024, using PostgreSQL. The data covers 17 teams and 50 grounds.

Tools: PostgreSQL, pgAdmin

Questions answered
Which teams won the most matches, and what were their win percentages?
Which teams win by the biggest margins?
Which matches were won by more than the average margin?
What is the head-to-head record between any two teams?
Which month had the most matches?
Which team has won most often at each ground?
Key findings
India was the strongest team, winning 22 of 26 matches (84.6%). Australia came second with 15 wins from 19 (78.9%).
India also won by the most runs, with an average margin of 55.7 runs when batting first. West Indies were next at 38.
England and India share the most wins by wickets, with 7 each.
June was the busiest month, with 36 matches.
SQL skills used
A PL/pgSQL function, matchup_result, that returns the head-to-head record for any two teams
Text parsing with SUBSTRING and POSITION to turn margins such as "24 runs" into numbers
Window functions: RANK, DENSE_RANK
Common table expressions (CTEs), UNION ALL and LEFT JOIN
Date functions: EXTRACT, TO_CHAR
