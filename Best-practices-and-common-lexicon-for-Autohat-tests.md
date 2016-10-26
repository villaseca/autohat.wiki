These are our guidelines for ensuring a scalable and maintainable test infrastructure

## Best practices

Spaces are the preferred indentation method.

#### Settings
* Implement suite setup and suite tear down for common setup like launching application, closing application.

#### Variables
* Use variables instead of direct hard coded values.
* Put variables inside a `.variable` file for easy maintenance.
* Avoid variable assignment in test cases.

#### Test Cases
* Avoid test case dependencies. Treat each test case as an independent identity.
* Try to minimize the test steps in a test case and should not exceed the level of 10 steps.

#### Test Suites
* Test cases should be grouped into functionally related test suites.

#### Keywords
* Keyword name should describe what need to be done rather than how it needs to be done.
* Better not to have documentation all if it is not required.
* Avoid complex logic inside this like for loops; rather utilize the external resources file to handle the programming part.
* Avoid sleep, use `Wait Until Keyword Succeeds`.

## Lexicon



## References

* [How to write good test cases using Robot Framework](https://github.com/robotframework/HowToWriteGoodTestCases/blob/master/HowToWriteGoodTestCases.rst)

* [Best Practices: Working with Robot Framework ](http://www.ufthelp.com/2015/10/best-practices-working-with-robot.html)
