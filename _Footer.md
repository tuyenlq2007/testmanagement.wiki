http://www.softwareqatest.com/qatfaq2.html

#What steps are needed to develop and run software tests? 

 The following are some of the steps to consider, depending on the project context (large, small, agile, non-agile, etc): (Note: these apply to an overall testing approach or manual testing approach; for more information on automated testing see the SoftwareQATest.com LFAQ page.) 

•Obtain user stories, requirements, functional design, internal design specifications, or other available/necessary information

•Obtain budget and schedule requirements

•Determine project-related personnel and their responsibilities, reporting requirements, required standards and processes (such as release processes, change processes, etc.)

•Determine project context, relative to the existing quality culture of the product/organization/business, and how it might impact testing scope, approaches, and methods.

•Identify the application's higher-risk and more important aspects, set priorities, and determine scope and limitations of tests.

•Determine test approaches and methods - unit, integration, functional, system, security, load, usability tests, whichever are in scope. 

•Determine test environment requirements (hardware, software, configuration, versions, communications, etc.)

•Determine testware requirements (automation tools, coverage analyzers, test tracking, problem/bug tracking, etc.)

•Determine test input data requirements

•Identify tasks, those responsible for tasks, and labor requirements

•Set initial schedule estimates, timelines, milestones where feasible.

•Determine, where appropriate, input equivalence classes, boundary value analyses, error classes

•Prepare test plan document(s) and have needed reviews/approvals

•Write test cases or test scenarios as needed. 

•Have needed reviews/inspections/approvals of test cases/scenarios/approaches.

•Prepare test environment and testware, obtain needed user manuals/reference documents/configuration guides/installation guides, set up test tracking processes, set up logging and archiving processes, set up or obtain test input data

•Obtain/install/configure software releases

•Perform tests

•Evaluate and report results

•Track problems/bugs and fixes

•Retest as needed

•Maintain and update test plans, test cases, test environment, and testware through life cycle












###What is 'good code'? 
'Good code' is code that works, is reasonably bug free, secure, and is readable and maintainable. Some organizations have coding 'standards' that all developers are supposed to adhere to, but everyone has different ideas about what's best, or what is too many or too few rules. There are also various theories and metrics, such as McCabe Complexity metrics. It should be kept in mind that excessive use of standards and rules can stifle productivity and creativity. 'Peer reviews', 'buddy checks' pair programming, code analysis tools, etc. can be used to check for problems and enforce standards. 
For example, in C/C++ coding, here are some typical ideas to consider in setting rules/standards; these may or may not apply to a particular situation:

minimize or eliminate use of global variables.
use descriptive function and method names - use both upper and lower case, avoid abbreviations, use as many characters as necessary to be adequately descriptive (use of more than 20 characters is not out of line); be consistent in naming conventions.

use descriptive variable names - use both upper and lower case, avoid abbreviations, use as many characters as necessary to be adequately descriptive (use of more than 20 characters is not out of line); be consistent in naming conventions.
function and method sizes should be minimized; less than 100 lines of code is good, less than 50 lines is preferable.
function/method descriptions should be clearly spelled out in comments preceding a function's/method's code.
organize code for readability.

use whitespace generously - vertically and horizontally
each line of code should contain 70 characters max.

one code statement per line.

coding style should be consistent throughout a program (e.g., use of brackets, indentations, naming conventions, etc.)
in adding comments, err on the side of too many rather than too few comments; a common rule of thumb is that there should be at least as many lines of comments (including header blocks) as lines of code.

no matter how small, an application should include documentation of the overall program function and flow (even a few paragraphs is better than nothing); or if possible a separate flow chart and detailed program documentation.
make extensive use of error handling procedures and status and error logging.

for C++, to minimize complexity and increase maintainability, avoid too many levels of inheritance in class hierarchies (relative to the size and complexity of the application). Minimize use of multiple inheritance, and minimize use of operator overloading (note that the Java programming language eliminates multiple inheritance and operator overloading.)

for C++, keep class methods small, less than 50 lines of code per method is preferable.

for C++, make liberal use of exception handlers


