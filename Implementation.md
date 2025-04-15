# Setup Requirements
Before running the project ensure the following:

* Python Version: Ensure Python 3.9.10 is installed.
## Installing Dependencies
```bash
$ pip install -r requirements.txt
```
## Initializing the Database
When connecting the project to a fresh empty database ensure the appropriate configuration is set then file then run the following command.

```bash
$ flask init
```

_For development run the serve command (what you execute):_
```bash
$ flask run
```



# How to Run as a Staff User in Development
1. Clone the Github Repository.
2. Install the dependencies.
3. Execute the application.
4. Sign up/ Log in to be authenticated.
5. Navigate through the system using the GUI.


# How to Run as an Admin User in Development
1. Clone the Github Repository.
2. Install the dependencies.
3. Add admin users from using terminal:
```bash
$ flask add_admin username firstname lastname email password faculty
```

4. Add students manually from using terminal:
```bash
$ flask add_student uni_id first_name last_name email faculty admit_term degree gpa
```

5. Add students from a csv using the terminal:
```bash
$ flask add_students csvpath
```

6. Edit students using the terminal:
```bash
$ flask edit_student uni_id field new_value
```

7. Remove students using the terminal:
```bash
$ flask remove_student uni_id
```




# How to Run as a Staff User in Development
1. Access the application through the deployed link url.
2. Sign up/ Log in to be authenticated.
3. Navigate through the system using the GUI.



# How to Run as an Admin User in Development
1. Access the application through the CLI.
2. Utilize the CLI for commands.

3. Add admin users from using terminal:
```bash
$ flask add_admin username firstname lastname email password faculty
```

4. Add students manually from using terminal:
```bash
$ flask add_student uni_id first_name last_name email faculty admit_term degree gpa
```

5. Add students from a csv using the terminal:
```bash
$ flask add_students csvpath
```

6. Edit students using the terminal:
```bash
$ flask edit_student uni_id field new_value
```

7. Remove students using the terminal:
```bash
$ flask remove_student uni_id
```
