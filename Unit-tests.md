This project uses unit tests to guarantee correctness of the code and make it easier to update dependencies without breaking anything.
## General rule
Whenever a new feature is implemented, the corresponding unit tests should also be written. The list below should be updated.

## How to run tests
The tests can be run by invoking ```scripts/run_tests.sh``` from the project root directory. The test database is generated the first time you run the script and kept in order to speed up the test execution.

**This means that you have to call ```scripts/delete_test_database.sh``` because the test database is not synchronized with the code!**

## Parts of the code for which tests exist
Currently, there are no tests.

## Test environment
Some testing data is stored in so called fixtures. The most important data is:
### Root user:
name: root<br />
password: root<br />
### Test users:
- name: Max Mustermann<br />
  password: testtest<br />
  email: example@host.com<br />

- name: Maxima Musterfrau<br />
  password: testtest<br />
  email: example_2@host.com<br />