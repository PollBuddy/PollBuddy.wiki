## Overview

Our backend uses the testing framework [Jest](https://jestjs.io/). Jest allows us to write tests, create test suites, and also provides us different checking futures where we could test different values. Testing is important to ensure every part of the Poll Buddy API works and returns the right information in all cases.

This wiki pages gives you an overall view of writing and running tests, and also a quick rundown of common syntax in a Jest test file. Refer to the Jest documentation for any further questions, and take a look at the already written test files for examples.

## Writing Tests

### Writing Router Tests

This is an overview of writing tests for our router files. The test files are located in the routes folder in the backend. Test files for each router can be identified by <router-name>.test.js (users.js - users.test.js).

There should be a test suite for every endpoint in the router. Tests should follow the pattern of GET request test then POST request tests and should also follow the pattern of tests that perform the action of the route and then tests to make error behavior works correctly as well. Refer to the users.test.js file when writing your tests to get proper way to write your tests.

## Running Tests

Running the tests is as simple as running `docker-compose -f docker-compose.test.yml up --build`. This will run both frontend and backend tests and will show if all the tests pass, or where your tests failed at so you can fix the problems. Testing is also setup with Github Actions, so every time you make a commit or pull request, the tests should be run automatically to ensure everything works.

## Jest FAQ

### describe("test_suite_name", callback) 

`describe` is a function Jest gives us to be able to create a test suite. Test suites are like a separator between different types of tests in the same file. For example, in the router tests, we create a different test suite for each specific route in our file. If all the tests in a test suite pass, then the test suite as a whole passes.

### it("test_name", callback)

`it` is a function Jest gives us to be able to create an actual test. These should be located in a test suite. This test must have some expectation and if all the expectations in a test pass then the test as a whole passes.

### exceptions

`exceptions` are a way we can test if a value matches another. These are used in tests, and if these exceptions fail, the test will fail. 

`expect(1).toBe(1);` is true, and if this was the only exception in our test, then the test will pass.

`expect(1).toBe(2);` is false, and therefore our test would fail.

### beforeAll(callback)
This function is called at the start of running tests in a file. It is called once before starting any tests. This is useful for test setup. This function call can also be placed in test suite to run it before all the tests in that test suite only. 

### beforeEach(callback)
This function is called at the start of each individual test. This is useful for resetting state needed for each test. If you define this in a test suite, then it will run before each test in that test suite.

### afterAll(callback)
Similar to beforeAll, but runs after all the tests are complete. This is useful for clean up after all your tests are finished.

### afterEach(callback)
This is run after each test. This is useful for a post-run reset vs the pre-run reset beforeEach offers. 
