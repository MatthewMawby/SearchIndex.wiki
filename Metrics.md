## Quality Metrics
We will keep track of metrics both to ensure that our system is behaving as expected,
but also to see how we can improve performance and behavior. Additionally, we will
use metrics to keep track of the software development process and to track the
quality of the code base. These metrics will help keep us honest and ensure that
we are meeting our software development and coding standards.

**Search Engine Quality Metrics**  
Scalability:
- Number of Failed Operations: This number should increase linearly with the size
of the index. If this increases faster than the size of the index, then we should
investigate the distribution of failure causes to see what is inhibiting scalability.

- Average Kinesis Iterator Age: The kinesis stream is one of the major Scalability
bottlenecks present in our application. If the kinesis iterator age is increasing, it
means requests are coming in faster than they can be processed by worker nodes. If
we see an increase here we will either need to increase the number of shards in our stream,
or increase the number of streams and use a consistent hash to decide which stream
to post records to.

Performance:
- Average Read Time: This is the core functionality of our index, and reads should
be very performant. It's also important that we don't see significant growth in this
figure over time. If we do, that means partition redistribution is not happening frequently
enough.

- Average Write Time: This is another core operation for our index. This operation
should remain consistent no matter what the size of the index, so any growth should
correspond directly with the size of the input. If this isn't the case, investigation
is required.

Correctness:
- Precision: This metric keeps track of what ratio of documents retrieved
are relevant. This metric will likely have to be generated using test fixtures
in the DEVO environment.

- Recall: This metric keeps track of the ratio of correct documents are retrieved
out of all relevant documents in the index. This metric will also have to be generated
using test fixtures in the DEVO environment to ensure we know the real state of the index.

**Software Development Process Metrics**

**Code Base Metrics**  
Average Function Length: This metric is used to determine if functions are performing
too much logic. This metric will be stratified for Python and Java. We will aim
for python files shorter than 200 lines and java files shorter than 300 lines

Average File Length: This metric can help us determine which packages or modules
are responsible for too much behavior. This will again by stratified by programming language.

Number of Clones (Java): This metric will utilize a tool named simian to help
us determine where logic is duplicated in our code. This will help us keep our
code loosely coupled so we can easily make changes. This ease of change helps
make our codebase highly maintainable.