
**ER-Diagram:**

https://drive.google.com/a/itggot.se/file/d/0B68q5RQU3nqLWGNiRWs2WlBHS00/view?usp=sharing







**User:**

| id | name            | mail                    | pwd          | admin    |
|----|-----------------|-------------------------|--------------|----------|
| 0  | Kappa Kappasson | kappa@keepo.com         | kappa123     | t        | 
| 1  | Yusif Yusifsson | yusif@alohasnackbar.com | keepo123     | f        |
| 2  | Adam Rondell    | adamrondell@google.com  | josefisking1 | f        |
| 3  | Berg Danielsson | bergetdanne@swag.com    | berg123      | f        |


**Info:**

| id | title           | text        | date                | user_id |
|----|-----------------|-------------|---------------------|---------|
| 0  | Uppdatering!    | lorem ipsum | 2016-04-20 21:09:20 | 1       |
| 1  | Välkommen       | lorem ipsum | 2016-03-19 02:29:01 | 1       |
| 2  | Användarvillkor | lorem ipsum | 2016-09-28 08:20:29 | 2       |


**Session:**

| id | rack-sess | last_renew          | user_id |
|----|-----------|---------------------|---------|
| 0  | ABC       | 2016-04-20 21:40:20 | 1       |
| 1  | DEF       | 2016-09-09 14:21:20 | 0       |
| 2  | GHI       | 2016-10-21 11:02:09 | 3       |


**Category:**

| id | name         |
|----|--------------|
| 0  | inloggning   |
| 1  | dator        |
| 2  | användarnamn |


**Question:**

| id | title              | text        | category_id |
|----|--------------------|-------------|-------------|
| 0  | Kan inte logga in  | lorem ipsum | 0           |
| 1  | Datorn statar inte | lorem ipsum | 1           |
| 2  | Datorn laddar inte | lorem ipsum | 1           |


**Question_files:**

| id | hash       | path               |  size   | question_id |
|----|------------|--------------------|---------|-------------|
| 0  | 1290310923 | ./q_files/img.jpg  | 12MB    | 1           |
| 1  | 9885042112 | ./q_files/gif.gif  | 17MB    | 2           |
| 2  | 4311901002 | ./q_files/file.jpg | 20MB    | 1           |


**Ticket:**

| id | title                | text        | date                | user_id | category_id |
|----|----------------------|-------------|---------------------|---------|-------------|
| 0  | Datorn fungerar inte | lorem ipsum | 2016-04-20 18:28:08 | 1       | 0           |
| 1  | Datorn startar inte  | lorem ipsum | 2016-02-28 15:15:28 | 0       | 0           |
| 2  | Kan inte logga in    | lorem ipsum | 2016-06-06 07:30:29 | 2       | 1           |


**Ticket_files:**

| id | hash     | path             | size | ticket_id |
|----|----------|------------------|------|-----------|
| 0  | 85209121 | .t_files/img.jpg | 12KB | 0         |
| 1  | 32789172 | .t_files/img.jpg | 23MB | 1         |
| 2  | 78912378 | .t_files/gif.jpg | 12MB | 2         |
