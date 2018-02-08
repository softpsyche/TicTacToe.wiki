# Welcome to the TicTacToe wiki!

The purpose of this repository is to try to demonstrate the value of different testing strategies for a given solution. In this particular case, tictactoe(ttt) was selected because it represents a domain that is pretty much universally understood. This allows the reader to focus on comparing testing strategies from the perspective of a 'domain expert' which is something that would be difficult to do with a less ubiquitous problem space. The motivation of this repository is to hopefully convince the reader that a _specific_(see definitions below)  [BDD](https://en.wikipedia.org/wiki/Behavior-driven_development) style approach to testing provides a more robust model of testing, documentation and maintenance vs low level implementation bound unit tests. 

In order to demonstrate this, we have a repository that contains implementations for simple ttt games as well some AI implementations and very simple console driven UI. It also contains two testing projects, one using a more common low level unit testing approach and another using a [BDD](https://en.wikipedia.org/wiki/Behavior-driven_development) style in specflow. We will compare these two approaches using the following common testing criteria:

* How fast are the tests?
* How much overlap does the test have, that is, how much code does it invoke that has nothing to do with what is being tested?
* How much code coverage does the approach provide?
* How good is the test at documenting the domain?
* Does the testing strategy aid in driving good design? If so, how much?
* How easy is it to identify the source of a breaking change when a test fails?
* How resilient is the test to refactoring of the implementation?

In addition, this repository contains a single branch. This branch contains a '[Code Refactor](https://github.com/softpsyche/TicTacToe/wiki/Code-refactor)' set of changes. The refactor does not apply to changes in any actual domain specifications, but instead represents an optimization or 'tech debt' cleanup. This cleanup represents particular implementations that may be inefficient, redundant, etc. This should help convince the reader that a test suite that is domain-centric is far more resilient to technical refactors than more traditional implementation bound unit tests would be.  

## But first, some definitions please...

Before we proceed, it is very important to nail down some definitions. Despite my best efforts, I have failed to find a good way to describe the specific testing approach that is employed here. By most definitions these tests would be considered closer to unit tests than integration tests. But rather than try to overload these words with yet one more confusing definition, we will instead opt to very specifically delineate what these tests ARE and what they are NOT. So with that being said, we will call these 'Domain tests' or 'DSL' for short (domain specific language) and they will have all the following properties:

* The tests are fast. But to be as technical as possible, they are 'fast' because they should NOT cross ANY process boundaries: they do not call out to databases, no-sql stores, APIs or even the file system. Never. Ever. Ever.
* The tests are independent of each other and can run in parallel in the same process.
* The tests are designed and built along a well defined domain seam, sometimes referred to as a 'feature'. If there is no real domain seam (which could be the case if this is some cross cutting concern or supporting service), then the tests are built around the 'technical domain' seam (think logging service for example).
* The tests provide first class documentation of the domain NOT the implementation.
* The tests are 'high level' enough that they get to be as agnostic as possible to low level implementation details. That is to say, they are 'refactor friendly'
* These 'domain tests' represent the bulk of our testing army. All other testing strategies represent a smaller share of the pie in our testing strategy (think of them as special forces there to supplement any gaps where this approach is less ideal). See the '[What is the shape of my test suite?](https://github.com/softpsyche/TicTacToe/wiki/What-is-the-shape-of-my-test-suite%3F)' for examples of different testing populations you might have seen in other environments.
* These 'domain tests' appropriately mock any dependencies that cross process boundaries and setup such mocks as to facilitate the specification testing that is done (note, sometimes this can be a bit difficult but the tradeoff is explained in depth later on).










