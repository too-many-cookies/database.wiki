| Table Name               | Field Name                      | Data Type     | Key(s)  | Purpose                                                                          |
|--------------------------|---------------------------------|---------------|---------|----------------------------------------------------------------------------------|
| semester_info            | semester_id                     | INT           | primary | Database identifying id for the semester_info table.                             |
| semester_info            | semester_code                   | INT           | -       | RIT code to identify semesters.                                                  |
| semester_info            | name                            | VARCHAR(10)   | -       | RIT semester name consisting of a season and a year.                             |
| class_info               | class_id                        | INT           | primary | Database identifying id for the class_info table.                                |
| class_info               | semester_id                     | INT           | foreign | Database identifying id to link a class and a semester together.                 |
| class_info               | name                            | VARCHAR(255)  | -       | RIT name for a specific class.                                                   |
| class_info               | class_code                      | VARCHAR(10)   | -       | RIT code to identify classes.                                                    |
| class_info               | class_section_number            | INT           | -       | RIT provided number to differentiate different sections of a specific class.     |
| professor_class_instance | professor_class_instance_id     | INT           | primary | Database identifying id for the professor_class_instance table.                  |
| professor_class_instance | class_id                        | INT           | foreign | Database identifying id to link a class and a professor together.                |
| professor_class_instance | professor_id                    | INT           | foreign | Database identifying id to link a class and a professor together.                |
| professor_class_instance | active                          | ENUM(‘A’,’I’) | -       | Check to mark a class that a professor has as active or inactive.                |
| professor_info           | professor_id                    | INT           | primary | Database identifying id for the professor_info table.                            |
| professor_info           | name                            | VARCHAR(255)  | -       | Professor’s name.                                                                |
| professor_info           | username                        | VARCHAR(255)  | -       | The sign in username for the operational analytics website.                      |
| professor_info           | password                        | VARCHAR(255)  | -       | The sign in password for the operational analytics website.                      |
| professor_info           | admin                           | ENUM(‘Y’,’N’) | -       | Check to mark a professor as an admin or not.                                    |
| professor_info           | active                          | ENUM(‘Y’,’N’) | -       | Check to mark a professor as active or inactive.                                 |
| professor_feedback       | professor_feedback_id           | INT           | primary | Database identifying id for the professor_info table.                            |
| professor_feedback       | professor_feedback_professor_id | INT           | foreign | Database identifying id to link a professor and a submitted feedback together.   |
| professor_feedback       | feedback                        | LONGTEXT      | -       | The written feedback submitted by a professor on the operational analytics site. |
| professor_feedback       | timestamp                       | DATETIME      | -       | The time that a feedback message is received.                                    |
| student_class_info       | student_class_info_id           | INT           | primary | Database identifying id for the student_class_info table.                        |
| student_class_info       | student_id                      | INT           | foreign | Database identifying id to link a class and a student together.                  |
| student_class_info       | class_id                        | INT           | foreign | Database identifying id to link a class and a student together.                  |
| student_info             | student_id                      | INT           | primary | Database identifying id for the student_info table.                              |
| student_info             | name                            | VARCHAR(255)  | -       | The name of the student that matches the student record.                         |
| student_info             | username                        | VARCHAR(255)  | -       | The username for the student that is used to sign into Solace.                   |
| logs                     | log_id                          | INT           | primary | Database identifying id for the logs table.                                      |
| logs                     | username                        | VARCHAR(255)  | foreign | Student username used to tie logs and students together.                         |
| logs                     | timestamp                       | VARCHAR(255)  | -       | The time that a sign in log is marked as occurring.                              |
| logs                     | successful                      | ENUM(‘Y’,’N’) | -       | Check marking a sign in attempt as either successful or unsuccessful.            |
| signin_alerts            | signin_alerts_id                | INT           | primary | Database identifying id for the aignin_alerts table.                             |
| signin_alerts            | username                        | VARCHAR(255)  | foreign | Student username used to tie sign in alerts and students together.               |
| signin_alerts            | date                            | DATE          | -       | The date that the failed log in attempts occurred on.                            |
| signin_alerts            | failed_count                    | INT           | -       | The number of failed sign in attempts that caused the alert to be generated.     |
| signin_alerts            | read_flag                       | ENUM(‘N’,’Y’) | -       | Check to mark an alert as read or not read.                                      |