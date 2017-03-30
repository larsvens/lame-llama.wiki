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