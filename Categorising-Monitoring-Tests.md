## Why categorise monitoring tests?
When you have a large and exhaustive monitoring test suite, not all tests may be of the same importance. Tests may thus
 be categorised by priority to enable filtering test results by priority
  
Additionally, the ability to categorise monitoring tests can be used to group tests by functionality. The possibilities 
  are endless! ;)
  
## How to categorise tests?
Categorising tests is easy. Simply annotate the Junit test with `MonitorCategory` annotation. Example:
  
    @MonitorCategory(name = "priority-1")
    @Test
    public void testThatPasses(){
      Assert.assertTrue(true);
    }
  
It is __not__ mandatory to categorise all tests. If the `MonitorCategory` annotation is not used for a test, the test
  gets categorised as `default`
  
## Viewing categorised test results
Categorised test results are made available as an HTTP resource of the following format:
`/tests/{categoryName}`

Example:
HTTP GET `http://localhost:8082/tests/priority-1`

Response:

    {
        tests: [
            {
                testClass: "me.atam.atam4j.dummytests.PassingTest",
                testName: "testThatPasses",
                category: "priority-1",
                passed: true
            }
        ],
        status: "ALL_OK"
    }


HTTP GET `http://localhost:8082/tests/default`

Response:

    {
        tests: [
            {
                testClass: "me.atam.atam4j.dummytests.FailingTest",
                testName: "testThatFails",
                category: "default",
                passed: true
            }
        ],
        status: "ALL_OK"
    }
    
    