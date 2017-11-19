## Coding Standards
The coding standards for Python, Java, and accompanying documentation are
enumerated below. Coding standards will be enforced via code reviews which will
be conducted with each pull request.

**Python**  
We will be following the PEP 8 style guide for Python. The Python version we will
use is Python 2.7.

Naming Conventions:

|Use Case |Convention|
|---------|----------|
|variables| snake case|
|methods | snake case|
|classes | upper camel case |
|modules | snake case |
|constants | constant case |

Note: Methods intended to be private to a given module or class must be snake case
prepended with an underscore.

Comments:  
In-line comments should be used to indicate the purpose of each block of code. All
publically available methods should be commented with the types of inputs and outputs.
All modules and classes should have a block comment explaining the purpose of the
module/class as well as any global/member variables.

The full Python style guide can be found [here.](https://www.python.org/dev/peps/pep-0008/)  


**Java**  
We will be following the Google Java style guide. The Java version we will
use is Java 9.

Naming Conventions:

|Use Case |Convention|
|---------|----------|
|package| lower case |
|classes | upper camel case |
|method names | lower camel case |
|constants | constant case |
| variables | lower camel case |

Comments:  
In-line comments should be used to indicate the purpose of each block of code. All
publically available methods should be commented with the types of inputs and outputs.
All classes should have a block comment explaining the purpose of the class as well
as the purpose of all member variables.

The full Java style guide can be found [here.](https://google.github.io/styleguide/javaguide.html)

**Documentation**  
All documentation will be written in markdown. Documentation will exist for every
class or module with an interface specified for all public methods. Each service
will be documented with a diagram to show both the structure of the service as well
as the flow of events during service execution. Documentation for each service will
link to documentation for each constituent class/module. Additionally, documentation
for each service must address all design considerations and consistency behaviors
thoroughly enough to determine the precise modifications to the state of the index
that each operation performs.