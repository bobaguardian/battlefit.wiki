[dbdiagram.io Schema](https://dbdiagram.io/embed/6208829a85022f4ee5841e2e)

# users
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| email         | string        | not null, unique  | 
| username      | string(50)    | not null, unique  |
| hashedPassword| string       | not null  |
| image     	| string	| nullable  |

# exercises
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| user_id       | integer       | not null, foreign key  | 
| muscle_group_id     | integer       | not null, foreign key  |
| name       | string(100) | not null | 
| description | string | nullable | 
| image | string | nullable | 

* `user_id` references `users` table
* `muscle_group_id` references `muscle_groups` table

# logs
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| user_id      | integer       | not null, foreign key  | 
| exercise_id  | integer       | not null, foreign key  |
| unit_id      | integer | not null, foreign key  |
| unit_count     | integer | not null |
| date  	| date	|    not null, default = now     |
| comment	| text   | nullable  |

* `user_id` references `users` table
* `exercise_id` references `exercises` table
* `unit_id` references `units` table

# muscle_groups
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| name       | string(100)  | not null | 
| image       | string       | not null | 


# units
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| name        | string(50)      | not null  | 

# BONUS
# monsters
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| name  | string(100) | not null  |
| level| integer | not null, default=1  |
| image | string | not null  |
| description  | string | not null  |


# battles
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| user_id      | integer       | not null, foreign key  | 
| monster_id  | integer       | not null, foreign key  | 
| exercise_id    | integer       | not null, foreign key  | 
| date	| datetime	| not null, default=now  |
| defeated | boolean | not null, default=false  |

* `user_id` references `users` table
* `monster_id` references `monsters` table
* `exercise_id` references `exercises` table


# battle_exercises - many to many join table between monsters and battles
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| battle_id      | integer       | not null, foreign key  | 
| exercise_id  | integer       | not null, foreign key  | 

* `battle_id` references `battles` table
* `exercise_id` references `exercises` table

# friends - many to many self join with `users` table
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| user_id1      | integer       | not null, foreign key  | 
| user_id2  | integer       | not null, foreign key  | 

* `user_id1` references `users` table
* `user_id2` references `users` table

