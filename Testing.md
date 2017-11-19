## Testing
Testing will be performed in two stages. First unit testing, to verify that individual
components and services behave as expected. This will help us to sift out simple bugs
before they manifest into complex system-wide errors. Once we complete our services
we will perform integration testing to ensure the operations work well with each other
and that all sub-components behave as expected when operating in conjunction.

### Unit Testing
Since we are using two different languages for our Lambdas, we will need to define
unit testing standards for both of them.

**Python**  
Python has a built in testing library 'unittest'. This library allows us to easily
create test classes as well as methods. It also provides an easy way to mock dependencies
which is critically important when writing unit tests for a large scale system.
Our python code should also be optimally testable, which means we should abstract
away dependencies with some sort of wrapper, and inject the wrapper as a dependency to other
components. This necessity for this will become obvious as the number of interactions
with outside services grows for a component.

In order to run the unit tests we will use PyTest with Coverage.py. These two libraries
work very well together, and can provide us with automated testing that reports unit
test coverage. PyTest can be easily integrated into testing scripts which could enable
us to create interesting metrics such as unit testing velocity. (What % of unpushed
code is covered by current unit tests)

**Java**  
The philosophy for testing Java is the same as with python, but the frameworks
for doing so are different. We will use Junit to create our test classes and to
run our tests. In order to mock dependencies, we'll use the Mockito library. The
Mockito library is powerful enough to mock dependencies, but it doesn't enable you
to mock private methods or members. This enforces good coding practices such as
using the builder pattern for dependency injection. Again, this helps ensure our
sub-components are decoupled which is important in the long run. We will use EclEmma
to keep track of our unit testing coverage for Java.

**Unit Testing Scenarios**  
As unit testing is specific to the code being tested, unit test cases will be
documented in the accompanying documentation for each module/class. We will largely
perform black-box testing to ensure that our tests do not break with changing
implementations, however some white box testing will be required to mock external
dependencies.

These are the scenarios that **MUST** succeed in order for correct Indexing behavior.

| Scenario | Expectation |
|----------|-------------|
| Acquire lock on Document | Lock field on Document is updated in database |
| Release lock on Document | Lock field on Document is updated in database |
| Acquire partition version number | Correct version number is returned for a given partition |
| Conditionally update partition | Partition version number and URI are updated if the partition version number has not changed. If the version number has changed the partition write restarts. |
| Read restarts for document conflicts | Read operations are re-run for tokens from the same document if the version numbers are conflicting |

### Integration Testing
Integration testing will be performed in order to ensure our Indexing operations
exhibit consistent behavior when used together. They also help us to ensure that
the behavior of each individual service is correct in terms of inputs and outputs.
This is critical for integration with other components.

In order to perform our integration testing, we will need a separate environment
not exposed to the outside world. We can accomplish this simply by duplicating our
AWS Services and changing the URIs in our component configuration. In this DEVO
environment we should be able to create an index state consistent with the index
state in the middle of another operation. For example, we could create a "mid-write"
state that has a non-expired pessimistic lock on a document, and partially updated
tokens for that document. Then we can call our read service on the index to ensure
that the consistency behavior we expect is exhibited. This provides an easy method
for testing how operations behave while other operations are in progress since it
would otherwise require perfect timing.

**Integration Testing Scenarios**  

| Scenario | Expectation |
|----------|-------------|
| Read while Write-in-progress | Read returns state prior to write |
| Write finishes during Read | Read returns the post write state. |
| Delete during Read | Read returns the post delete state. |
| Write while delete in progress | Write succeeds and the document is not deleted. |
| Resize during Read/Write/Del | Read/Write/Del exhibit normal behavior. Resize operation restarts for the given partition if interrupted by a write or delete. |
| Read | Read works with expected input/outputs |
| Write | Write works with expected input/outputs |
| Delete | Delete works with expected input/outputs |

The expected inputs/outputs formats for testing can be found in the sections
detailing each operation. In all of these scenarios the 'state' refers to the
document version.