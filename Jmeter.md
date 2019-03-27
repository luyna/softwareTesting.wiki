![](https://www.guru99.com/images/Jmeter.png)
Thread Group
Thread Groups is a collection of Threads. Each thread represents one user using the application under test. Basically, each Thread simulates one real user request to the server.
![](https://www.guru99.com/images/ThreadGroup.png)

Samplers
As we know already that JMeter supports testing HTTP, FTP, JDBC and many other protocols.
We already know that Thread Groups simulate user request to the server
But how does a Thread Group know which type of requests (HTTP, FTP etc.) it needs to make?
The answer is Samplers
The user request could be FTP Request, HTTP Request, JDBC Request...Etc.
![](https://www.guru99.com/images/Samplers.png)

Listeners
Listeners: shows the results of the test execution. They can show results in a different format such as a tree, table, graph or log file
![](https://www.guru99.com/images/Listners.png)

Test Plan?
Test Plan is where you add elements required for your JMeter Test.
It stores all the elements (like ThreadGroup, Timers etc) and their corresponding settings required to run your desired Tests.
![](https://www.guru99.com/images/TestPlanJmeter.png)


**Load Testing:** Modeling the expected usage by simulating multiple user access the Web services concurrently.

**Stress Testing:** Every web server has a maximum load capacity. When the load goes beyond the limit, the web server starts responding slowly and produce errors. The purpose of the Stress Testing is to find the maximum load the web server can handle.

Before testing the performance of target web application, we should determine-
* Normal Load: Average number of users visit your website
* Heavy Load: The maximum number of users visit your website
* What is your target in this test?




