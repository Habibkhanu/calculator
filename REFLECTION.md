# Reflection

## Design choices

Originally, I used `test_calculator.py` for all my tests, but I felt that this was becoming less organised as I added more functionality. Following the step-by-step instructions, I created a separate `test_batch_calculator.py` file for the batch calculator tests. This made it easier to keep the tests organised and distinguish between testing individual calculations and testing the batch processing functionality.

I also structured `batch_calculator.py` so that it goes through each check one by one. This makes the code easier to follow and understand. I used separate error codes, such as `DIVISION_BY_ZERO`, `INVALID_NUMBER` and `UNKNOWN_OPERATION`, so that different errors could be identified rather than the program simply stopping.

## Testing

I used pytest to test the calculator and check that the different operations worked correctly, including positive numbers, negative numbers, decimals and invalid inputs. In my recorded fresh-checkout testing, all 19 tests passed. I also tested the batch processor using normal and mixed CSV files. The normal file processed 6 records successfully, while the mixed file processed 8 records, with 4 successful calculations and 4 errors. This demonstrated that the batch processor could continue processing other records even when some calculations failed.

## Diagnosing and fixing a failure

During my review of the pull request, I noticed that I had not properly tested division by zero. I added a test to check that dividing 7 by 0 returned the expected `DIVISION_BY_ZERO` error. Initially, the test failed because `process_calculation()` was raising a `NotImplementedError`. I investigated the failure and realised that the function still needed to be implemented. I then implemented the calculation logic and added the necessary validation and error handling. 

## Local testing and CI

I created `check.sh` to run my tests locally and configured a `hooks/pre-commit` file to run the checks automatically before committing. I tested this by deliberately making a test fail. The hook stopped the commit, and once I fixed the problem, it allowed the commit to go through. I also used GitHub Actions to run the tests independently. My local environment used Python 3.12.3, whereas CI used Python 3.13. This helped me understand why it is important to check that software works in different environments.

## Containers

I used a Dockerfile based on `python:3.10-slim` to build the calculator image. Used Podman 4.9.3 to run Docker-compatible commands.  In my smoke test, the container processed 6 records, with 4 succeeding and 2 returning expected errors. I compared the generated output with `smoke-test/expected.csv` using `diff -u -w`, and no differences were reported.

## Next improvement

If I continued developing this project, I would improve the range of tests, particularly for unusual inputs and larger CSV files. I would also improve the error messages to make it clearer why a calculation has failed. Overall, this coursework has helped me understand how testing, Git branches, pull requests, CI and containers work together during software development.