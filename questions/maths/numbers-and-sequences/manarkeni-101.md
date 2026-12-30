---
choices:
  - "1390"
  - "1750"
  - "5879"
answers:
  - "4488"
tags:
  - "manarkeni"
---
In a school, 5184 students including one Coordinator are divided into teams for an event, such that each team has odd number of students starting from 3. On the day of event last 5 teams are removed as the students are absent. How many students are there in the teams who are participating in the event?

---
Consider Coordinator as student to make the series as sum of first 'n' odd numbers as the team size is starting from (3+5+7+....2n-1). Total students = 5184 => sum of all students in all teams = n² = 5184 => n=72 => there are 72 teams => students in last team = 2n - 1 = 2 (72) - 1 = 144 -1 =143. => Sum of students in last 5 teams = 143+141+139+137+135 = 695 => students in the remaining teams = 5184 - 695 = 4489 - 1 = 4488 => 1 is subtracted as coordinator is not counted, only students count has to be taken.
