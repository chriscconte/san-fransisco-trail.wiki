## Coverage Testing Analysis


We chose to use as our coverage tool the node module istanbul, and to publish our results on coveralls.com, in order to be able to give a public address on our Github, relating to all of our tests and their execution of our code. We began in our first istanbul tests with a coverage of only around 50%, and some small errors that were causing a couple tests to fail. After all of our original tests succeeded, we progressed to our investigation of what was not being run. Our pursuit began on extraneous functions. By that we mean those which were used at one point, but became obsolete during a refactor. These functions are simultaneously sources of error and unpredicted behavior. One could use the function at a later point with an alternative purpose that all those cases which we imagined (and thus implemented), and get an unexpected result, either due to a bug not tested, or otherwise. These functions also could run into future implementations, and interact with objects related to those present. This is not to mention the inconvenience that it dilutes our coverage percentage. 
Second, using the instanbul coverage reports, we could investigate those functions which we have not tested, and those branches which were not reached. We began by writing more test-to-fail cases relating to branches that returned errors. We tested the code for trying to emit events to a game that doesn’t exist, we tested the code for emitting events when our server wasn’t expecting it. We also tested unit-wise some more behavior tests, for example, testing that our hunt phase does not repeat words in the same round. We also read in our tests that some branches, which had essentially the same function, were being counted as branches that were not being covered. For our GameController, we have a qualifier for ever event from the user pertaining to wether or not they correspond to a game. If a game does not exist, then we ignore the socket event. This is abstracted and reduced to a single line conditional. These repeating conditionals we designated istanbul to ignore, because this type of coverage is primarily semantic, we are testing all of the logic without testing every single instance of that logic. 
Finally a large source of untested code was within io.js, our router. Fundamentally this needs to be fixed via a refactoring of a lot of that logic to the phase objects themselves. However, that is still in progress and it is important to keep having a functioning program. We wrote more tests, which are black box tests, which reach io.js. These tests were furthering our test-to-fail cases, and as well calling each legitimate socket emission and verified that their responses were received, and the content of those responses was as expected. Next we looked again at our coverage tests in order to expand our black box testing of the router and increased it to 85%. What we did not test were those time based events, which included the interval functions that play a part in the ending of both of our components. While our coverage is not 100% it is very close to being, and the most complex of our logic is covered. What is missed is simply some calls to unit tests within the context of our router. In order to evade the troubles that time based events pose to testers, we must take the unit approach. That is to say we must mock the interval function to return expected values, in order to test the behavior of functions called by those timers. 


## Starting Coverage Report



## Ending Coverage Report


## Current Coverage Report

Note that our beginning coverage tests were done without having connected to our continuous integration tool, thereby limiting the history to more recent test. 

https://coveralls.io/github/chriscconte/san-fransisco-trail
