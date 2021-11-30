## Overview

Our backend uses the testing framework [Jest](https://jestjs.io/). Jest allows us to write tests, create test suites, and also provides us different checking futures where we could test different values. Testing is important to Poll Buddy API to ensure everything works and to ensure the backend is running and is returning the right information at all times.

This wiki pages gives you an overall view of writing, running tests and also a quick rundown of common syntax in a jest test file. Refer to the jest documentation for any further questions. Also reach out to me or look at already written test files to get more information on jest tests.
 
## Writing Tests

### Writing Router Tests

This is an overview of writing tests for our router files. The test files are located in the routes folder in the backend. Test files for each router can be identified by <router-name>.test.js (users.js - users.test.js).

There should be a test suite for every endpoint in the router. Tests should follow the pattern of GET request test then POST request tests and should also follow the pattern of tests that perform the action of the route and then tests to make error behavior works correctly as well. Refer to the users.test.js file when writing your tests to get proper way to write your tests.

## Running Tests

Running your tests are as simply as just writing the `jest` on the command line. Ensure you are in the backend folder (pollbuddy -> PollBuddy-Server -> backend). This will bring up if all your tests pass or where your tests failed at so you can update them and write tests. Testing is also setup with Docker so every time you make a commit your tests should automatically be ran to ensure all tests are still working.

You can also run `jest --coverage` to get useful insights on the overall testing state of PollBuddy where we can how far our tests cover. 

## Jest FAQ

### describe("test_suite_name", callback) 

describe is a function jest gives us to be able to create a test suite. Test suites are like a separator between different types of tests in the same file. For example in the router tests, we create a different test suite for each specific route in our file. If all the tests in a test suite pass then the test suite as a whole passes.

### it("test_name", callback)

it is a next function jest gives us to be able to create an actual test. These should be located in some test suite. This test must have some expectation and if all the expectations in a test pass then the test as a whole passes.

### exceptions

exceptions are a way we can test a value matches another. These are used in tests and if these exceptions fail the test will fail. 

`expect(1).toBe(1);` is true and if this was the only exception in our test the test will pass.

`expect(1).toBe(2);` is false and so our test would fail.

### beforeAll(callback)
This function is called at the start of running tests in a file. It is called once then every test is ran. This is useful for test setup. This function call also be placed in test suite and is ran before all the tests in that test suite. 

### beforeEach(callback)
This function is called at the start of each individual tests. This is useful for resetting state needed for each test. If you define this in a test suite it will run before each test in that test suite.

### afterAll(callback)
Similar to beforeAll but runs after all the tests are complete good for clean up after all your tests are finished.

### afterEach(callback)
This is ran after each tests. This is useful for a post reset vs the pre reset beforeEach offers. 



