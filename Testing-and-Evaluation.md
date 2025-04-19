# Demo Video Link
* [Demo Video](https://youtu.be/2MSwoLqixO0)

# Tests Performed


Unit and Integration tests are created in the App/test. Look at the user test command in wsgi.py for example

You can execute all tests as follows

```bash
$ pytest
```

```python
@test.command("user", help="Run User tests")
@click.argument("type", default="all")
def user_tests_command(type):
    if type == "unit":
        sys.exit(pytest.main(["-k", "UserUnitTests"]))
    elif type == "int":
        sys.exit(pytest.main(["-k", "UserIntegrationTests"]))
    else:
        sys.exit(pytest.main(["-k", "User"]))
```

You can then execute all user tests as follows

```bash
$ flask test user
```

You can then execute all user unit tests as follows

```bash
$ flask test user unit
```

You can then execute all user integration tests as follows

```bash
$ flask test user int
```

## User Acceptance Tests
* User Acceptance Test (Sign Up)
* User Acceptance Test (Log In)
* User Acceptance Test (Home Page)
* User Acceptance Test (Log Out)
* User Acceptance Test (View User’s Profile (Staff))
* User Acceptance Test (View Student Profile)
* User Acceptance Test (View Student Leaderboard Page)
* User Acceptance Test (Create Review)
* User Acceptance Test (Edit Review)
* User Acceptance Test (Delete Review)
* User Acceptance Test (Create Comment)
* User Acceptance Test (Create Reply)
* User Acceptance Test (View Comments/Replies)
* User Acceptance Test (Like/Dislike Review)
* User Acceptance Test (View Karma History)
* User Acceptance Test (View Student Page)



## Unit Tests

```python
@test.command("unit", help="Run all Unit tests")
def all_tests_command():
    sys.exit(pytest.main(["-k", "UnitTests"]))
```

You can then execute all unit tests as follows

```bash
$ flask test unit
```

* test_new_user()
* test_hashed_password()
* test_check_password()
* test_get_json()
* test_new_student()
* test_new_staff()
* test_get_json()
* test_new_review()
* test_new_comment()
* test_new_reply()
* test_new_karma()

## Integration Tests

```python
@test.command("int", help="Run all Integration tests")
def all_tests_command():
    sys.exit(pytest.main(["-k", "IntegrationTests"]))
```

You can then execute all integration tests as follows

```bash
$ flask test int
```

* test_create_user()
* test_update_user()
* test_update_name()
* test_update_email()
* test_update_password()
* test_update_faculty()
* test_create_student()
* test_get_student_by_name()
* test_get_studens_by_degree()
* test_get_students_by_faulty()
* test_get_student_by_UniId()
* test_create_staff()
* test_get_staff_by_name()
* test_create_review()
* test_get_review()
* test_delete_review()
* test_delete_review2()
* test_edit_review()
* test_edit_review2()
* test_create_comment()
* test_get_comment()
* test_get_all_comments_review()
* test_get_all_comments_staff()
* test_delete_comment()
* test_edit_comment()
* test_create_reply()
* test_get_reply()
* test_get_all_replies_comment()
* test_get_all_replies_staff()
* test_delete_reply()
* test_edit_reply()
* test_get_parent_reply()
* test_get_root_parent_reply()
* test_create_karma()
* test_get_karma()
* test_like_karma()
* test_dislike_karma()
* test_karma_history()


## Performance Tests

* locust_create_Comment
* locust_createReply
* locust_createReview
* locust_dislikeReview
* locust_editReview
* locust_home
* locust_likeReview
* locust_login
* locust_student

Performance tests are created in the App/test. Look at the user test command in wsgi.py for example

```python
@test.command("perf", help="Run performance tests")
@click.argument("target", default="all") 
@click.option("--users", default=100, help="Number of concurrent users to simulate.")
@click.option("--ramp", default=10, help="Rate at which users are spawned (users per second).")
@click.option("--duration", default="1m", help="Run time duration")
def performance_tests_command(target, users, ramp, duration):
    locust_file_map = {
        "login": "App/tests/locust_login.py",
        "home": "App/tests/locust_home.py",
        "create_review": "App/tests/locust_createReview.py",
        "edit_review": "App/tests/locust_editReview.py",
        "create_comment": "App/tests/locust_createComment.py",
        "create_reply": "App/tests/locust_createReply.py",
        "like_review": "App/tests/locust_likeReview.py",
        "dislike_review": "App/tests/locust_dislikeReview.py",
        "student": "App/tests/locust_student.py",
    }

    if target == "all":
        for name, file in locust_file_map.items():
            print(f"Running performance test: {name}")
            subprocess.run([
                "locust", "-f", file, "--headless", "-u", str(users), "-r", str(ramp),
                "--host", "https://8080-500brainnot-studentcond-0z6711a4bxh.ws-us118.gitpod.io", "--run-time", duration, #Gitpod url: https://8080-500brainnot-studentcond-0z6711a4bxh.ws-us118.gitpod.io
                "--csv", f"perf_results/{name}"
            ])
    elif target in locust_file_map:
        file = locust_file_map[target]
        subprocess.run([
            "locust", "-f", file, "--headless", "-u", str(users), "-r", str(ramp),
            "--host", "https://8080-500brainnot-studentcond-0z6711a4bxh.ws-us118.gitpod.io", "--run-time", duration, #Gitpod url: https://8080-500brainnot-studentcond-0z6711a4bxh.ws-us118.gitpod.io
            "--csv", f"perf_results/{target}" 
        ])
    else:
        print(f"Unknown performance target: {target}")
```

Ensure that the host URL matches the URL which the flask app runs on. You can then execute all performance tests as follows

```bash
$ flask test perf
```

You can then execute performance tests for only login as follows

```bash
$ flask test perf login
```

You can then execute performance tests for only login with custom user, ramp and duration values as follows

```bash
$ flask test perf login --users 50 --ramp 5 --duration 40s
```
