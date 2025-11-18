# Unit Tests vs Integration Tests

A discussion surrounding some of the typical feedback I've received over the years:
```
Is using AutoFixture like a DI container worthwhile?  Can't I just use the Asp.Net Core Test Server instead?
```
It depends... 

Should you use the Asp.Net Core test server?  Yes!  

Should you write unit tests for Asp.Net Core controllers (or minimal endpoints)?  Yes!

The Asp.Net Core Test Server gets you much closer to the application configuration that you will use in production.  Using this is definitely something that you should try to do.  We are however, entering the world of integration tests, with all the added complexity that brings together with slower test execution and increased resources required.

## Writing Unit Tests

The nice thing about using unit tests, and especially making use of AutoFixture, is that you can minimise the test setup required.  Tests should be able to run fast enough, that you can maintain a strict isolation between tests, and therefore should be able to be executed in parallel without any problem.  
With a little bit of effort, they will be relatively easy to write and maintain.  Test execution should be fast enough, and resources consumed low enough, that it is possible to use automatic test runners (e.g. NCrunch) for these tests and have them running all the time.  It is amazing how good programming can be when you are always getting feedback from your tests.

Configuring the object graph that you are testing is all going to have to be done manually by you.  You will, over time, figure out good abstractions to reuse this work across your test suite (builders, test data generators, test data recipes, etc.). Your tests will naturally push in certain directions, as you figure out how to reduce the time and effort spent maintaining the tests.  Minimising use of mocks, creating standard data sets for tests, and other patterns will occur to you over time.

## Writing Integration Tests

Writing unit tests, with or without AutoFixture, is not going to be able to exercise the Asp.Net Core http request pipeline.  That means no Authentication, no Authorization, nor any other middleware that you may have configured.  In an ideal world you will have at least some tests with this configuration in place.  This will be both a blessing and a curse.

The Asp.Net Core Test Server is expensive to use.  It is relatively slow to start, to the point where Microsoft recommend using one instance per test fixture (i.e. typically one instance per test class).  This is even before we consider databases and other surrounding services.  If your application does expensive things like building a cache on startup, then this will further consume compute resources and time in your test runs.  Choices will have to be made about how much configuration is overridden to support testing.  There are good options available for a lot of these problems. TestContainers, to name one obvious solution, are versatile and fast.  There is no guarantee however, that there are easy solutions for every problem.  Dealing with Authentication has proved to be a very time consuming process for me.

Balancing test isolation against minimising execution times and resources consumed is going to have to be something that you experiment with.  The test frameworks don't necessarily give you good abstractions to help with this.  My own experiences with trying to get NUnit to work with this was quite frustrating.  I am hoping the experience with other testing frameworks will be better.  In principle xUnit does provide some useful abstractions for managing test fixtures and lifetimes, but I don't have the experience of using them in a large enough test suite to know what limitations they might have.

## How to Find the Balance?

The relatively simple and fast execution of unit tests vs the more realistic, complex configuration provided by an integration test, together with it's slower test execution times.  How do you achieve a balance?  So much is dependent on the application in question, the developers who have to work with it, and the time they have to devote to testing.  

The general principles I would follow to try and make that determination are:
- how fast I can get test feedback to developers
- how well can I manage the extra complexity of integration tests

## Fast Feedback

The point of automated tests is to provide feedback to developers about the state of the application they are developing.  The sooner this feedback can get to them, the more valuable it is, and the sooner defects can be fixed.  In my experience, builds (with tests run) that take more than 15 minutes will result in developers losing attention.  They get the status of being "expensive" to run, and therefore are run less often.  Builds should be fast and run often.  Less than 10 minutes is ideal.  Run builds on every commit, on Pull Requests, on merges to main.  Also run builds on a schedule.  Invest in keeping build time as low as possible.

## Managing Complexity

Invest in standard configurations and patterns of setting up both integration tests and unit tests.  Invest in ways of creating test data sets.  This could be from creating databases from anonymized production data, or clever use of builders or test data generation libraries.  In my experience, and across multiple jobs, we consistently under invested in ways to create test data.  Not, I believe, because it wasn't valuable, but because it was difficult to get started.  Don't avoid that pain.

All the usual advice about testing the most valuable features (for your preferred definition of valuable) also apply.  You should enlist the help of the rest of the business to help figure this out.  Don't guess at this.
