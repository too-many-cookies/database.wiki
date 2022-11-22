## About

The database schema is initiated on the first run by the Dockerfile. After initiation, the database schema is preserved in a persistent volume that can be reattached to updated versions of the database image.

## Diagram

![erd](https://cdn.discordapp.com/attachments/945811489321807873/1043922617301737482/image.png)

## Table descriptions

- `semester_info`: This table is used to store information about different semesters in order to tie classes to a specific semester.
- `class_info`: This table is used to store information about specific classes such as the name and other RIT identifying information.
- `professor_info`: This table is used to store information about professors and administrators who have sign-ins to the operational analytics website such as usernames and passwords.
- `professor_class_instance`: This table is used to store connecting information between classes and professors.
- `professor_feedback`: This table is used to store feedback from professors submitted on the operational analytics website as well as to link feedback to the professor who submitted it in case an administrator needs to reach out to that professor for more detail.
- `student_info`: This table is used to store information about students who are in a class that used or relies on having access to Solace so that their professors can see who is in their class as well as other needed information.
student_class_info`: This table is used to store connecting info between classes and the students in those classes.
- `logs`: This table is used to store information received from the logs files read in from Solace as well as tie those logs to the specific students who generated them. Populated by ETL.
- `signin_alerts`: This table is used to store generated alerts to notify professors who have in their classes a student who may be having issues using solace due to a large number of failed sign-in attempts. Populated by a database trigger.