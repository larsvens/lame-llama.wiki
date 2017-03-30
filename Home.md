Welcome to the lame-llama wiki!
# Iteration 1 - v0.1:
* Nice to expand from using the bare minimum functionality of github, e.g issue tracker and wiki!
* We all used git before, but only used minimum functionality, branches, tags etc.
* We chose to use python instead of java, which alters the use of the build tool. We used PyBuilder as an Ant-equivalent, but it is used for running the tests, and checking code coverage rather than building.

# Iteration 2 - v0.2:
* TDD was not trivially implemented due to the very limited functionality of each unit. A method printing "hello" is naively tested by examining if the output is "hello". It's not a very generic approach, what if I change the "hello" to "hi" obviously the test will fail even though the goal of saluting the using was accomplished.
* Distributed work often comes with merge conflicts
* We had had compatilibity issues between those in the group using Python 2.7, and the onces using Python 3.5. Additionally some issues might be related to using Linux and Windows.
* Git and in particular Github is a very suitable tool for distributed teams. 
* Something perhaps a little suprising is that developing unittests on an appropriate level is nontrivial.

# Iteration 3 - v0.3:
* In the previous iteration we claimed that the simplicity of the methods posed problems on testing. This iteration we claim that the contrary, that the complexity of method makes it hard to test. When methods grow more complex they become hard to test. For instance testing if two word rhymes is non-trivial.
* Doing code review is good for spreading the knowledge concerning the implementation in the group

# Iteration 4 - v0.4:
* We have recieved a code review from another group, the results were very enlightning. It is very easy to fall into the trap of not being able to see the forest for the trees. The feedback we got from the code review was that we should extend our testing to provide more code coverage.
* Travis was quite easy to set up for using with Python and PyBuilder. And it works fine, building each time someone pushes to the repo. However, since all dependencies are re-installed each time it takes a while for the server to download the entire corpus from nltk database.
* Comment on code review?
* As a whole this was a good assignment for getting familiar with different methods used in software engineering. It was worth the effort. The idea of scalability in the iterations was good, so that each group can maximize its subjective impact/effort quota.

--->> We consider this assignment to be NOT done <<--- (remove NOT when done with code review)