Test management is the art of planning and directing a test assignment
to success.

# What is Test Management?
Test management, process of managing the tests. A test management is also performed using tools to manage both types of tests, automated and manual, that have been previously specified by a test procedure.
Test management tools allow automatic generation of the requirement test matrix (RTM), which is an indication of functional coverage of the application under test (SUT).
Test Management tool often has multifunctional capabilities such as testware management, test scheduling, the logging of results, test tracking, incident management and test reporting.

# Test Management Responsibilities:

•	Test Management has a clear set of roles and responsibilities for improving the quality of the product.

•	Test management helps the development and maintenance of product metrics during the course of project.

# Test Manager Responsibilities:

•	The test manager's role in performing risk management (risk assessment workshops and risk mitigation management), reviews, assessments, quality gate evaluation, quality assurance and audits are covered in detail. How to report test results and how to interpret results by evaluation of exit criteria is elaborated upon. The metrics are described which are presented in a Key Performance Indicator (KPI) dashboard and play a crucial role in the management of the test process.

•	The expert test manager is expected to select or create, evaluate and improve the most appropriate approach for a given situation, which implies that several right approaches can occur simultaneously, of which no individual approach stands out significantly. It is up to the expert test manager to find a suitable approach or combination of approaches which fit the organization in order to meet or exceed the given objectives.
Test Manager Tasks:

•	Lead the test management within an organization, project or program to identify and manage critical success factors with management commitment at CEO/Board level

•	Take appropriate business-driven decisions on a test management strategy and implement organization wide commitment and compliance based on quality KPIs

•	Assess the current status of the test management, propose step-wise improvements and show how these are linked to achieving business goals within the organizational context of test management (organization or project/program)

•	Set up a strategic policy for improving the test management and the testing, and implement that policy in an organization

•	Analyze specific problems with the test management and its alignment with other roles or management areas in the project/organization, and propose effective solutions

•	Create a master test plan with matching governance dashboard to meet or exceed the business objectives of the organization or a project/program

•	Develop innovative concepts for test management (project) organizations which include required roles, skills, methodologies (tools) and organizational structure

•	Establish a standard process for implementing test management in an organization (project/program) with standardized delivery based on quality KPIs

•	Lead an organization to improve the test management process and manage the introduction of changes

•	Understand and effectively manage the human issues associated with test-project management and implement necessary changes


The test management documentation comprises:
#  Test policy
#  Test strategy
Test strategy identifier

## The overall test strategy may be chosen among the following possible approaches to the testing:

 Analytical—Using for example a risk analysis as the basis

In analytical strategies, such as risk-based testing, the test team analyzes a test basis to identify the test
conditions. The results of the analysis form the basis of the test effort. Analytical test strategies tend to be
thorough, excellent for quality risk management, and good at finding bugs. Analytical test strategies are
primarily preventive and require significant early-project time and effort.

 Model-based—Using for example statistical models for usage

In model-based strategies, such as those relying on operational profiles, you design, implement, and execute
your tests based on models of system behavior. If the models capture the system's essential elements, your
tests will be good. So model-based strategies rely on the ability of the tester to develop good models. These
strategies fail when the models, or the testers building the models, fail to capture the essential or risky aspects
of the system.

 Consultative—Using technology guidance or domain experts

In consultative strategies, such as those where users or programmers determine what is to be tested, the test
manager trusts that some other group of people knows best what should be tested. The test manager asks them
for the test conditions to cover and covers those conditions. The other group also acts as the primary test oracle,
in that we'll ask them to determine the expected results. This strategy can be appropriate when the test team is
brought in primarily to serve as the hands and eyes of another group, such as with some types of outsourced
testing, but generally, it is a poor substitute for professional testing.

 Methodical—Using for example checklists or experience

In methodical strategies, such as those that follow checklists of quality characteristics, you follow some standard
catalog of test objectives. Methodical strategies are lightweight and effective for stable systems and for systems
that are similar to ones you've tested previously. However, significant changes will make these strategies
ineffective, at least unless some adjustment to the catalog of test objectives occurs

 Heuristic—Using exploratory techniques

In dynamic or heuristic strategies, such as those based on bug taxonomies or software attacks, you use general
rules about how software fails; lists of important software areas, features, and behaviors; or lists of common
software data structures and operations to make educated guesses to focus the testing. These test strategies will
minimize structure, maximize flexibility, and, typically, focus on finding bugs (rather than building confidence or
reducing risk). The lack of structure and documentation means that they lack detailed coverage information and
do not systematically reduce quality risks or incorporate any preventive elements. These weaknesses aside,
using a purely dynamic strategy is better than not testing at all. Better yet, you can blend dynamic strategies
with analytical strategies, providing a good way to check for gaps in the analytically designed tests.

 Standard-compliant—Using given standards or processes

In process- or standard-compliant strategies, such as those based on IEEE 829, you follow some process or
standard promulgated by a standards committee or group of wise people somewhere. These strategies can save
you the time and energy of devising your own methodologies. However, if the overall mission of testing that you
have is different from the ones that the creators of the standard know, or if the test problems you are struggling
with are not those that the creators of the standard have resolved, then you'll find that this borrowed approach
fits about as a well as a borrowed tuxedo.

 Regression-averse—Using automation and reuse of scripts

Finally, in regression testing strategies, such as those that rely on extensive functional test automation, we focus
on test repetition and smart test selection to try to minimize the risk of breaking something that already works.
For stable systems that are changing only slowly, these strategies can make sense. However, there is always the
risk that new features will be poorly tested and, should the rate of change accelerate, the test coverage for
recently added features will be left behind. In addition, even given a good approach for test automation, a rapidly
increasing automated regression test set can overwhelm the abilities of the test team to run and analyze all the
test results.

#### 1. Introduction

Purpose of the document

Scope of the strategy

References to other plans, standards, contracts, and so forth

Readers' guide

#### 2. Standards to use

IEEE 829, Test Documentation.
“Test-Nice”—the company standard for test specifications.

#### 3. Risks to be addressed

The basis for the strategy can be the product risks to mitigate by the testing.

##### 3.1 Risks and contingencies

3.1.1 Risk Estimation

3.1.1.1 Project Risks estimation:

See kinds of risks in https://en.wikipedia.org/wiki/Risk-based_testing

#### 4. Levels of testing and their relationships

The levels can for example be:

 Component testing

 Component integration testing

 System testing

 System integration testing

 Acceptance testing


#### For each level, as appropriate

##### 4.1 Entry criteria

An entry criterion for the system test could be that the system requirements
specification has passed the first review.

The strictness of the entry criteria depends on the risk: The higher the risk
the stricter the criteria

4.1.1 Features to be tested( Test Conditions)

The example here is based on the EuroBonus scheme of StarAlliance. This short description is taken from the SAS Web site:

There are 3 member levels: Basis, Silver, Gold. Your member level is determined by the number of Basis Points you earn within your personal 12-months period. You will automatically be upgraded to Silver Member if you earn 20.000 Basis Points during your earning period. If you earn 50.000 Basis Points in the period, you become a Gold Member. The earning period runs from the first day in the joining month and 12 months forward.

Some of the test conditions that which can be extracted from this are:

1) When the sum of basis points is less than 20.000, the member status is Basis.

2) When the sum of basis points is equal to or greater than 20.000, the member level is set to Silver.

3) When the sum of basis points is equal to or greater than 50.000, the member level is set to Gold.

There are many more—and just as many questions to be posed!

4.1.2  Features not to be tested


##### 4.2 Exit criteria

The testing exit or completion criteria are a specification of what needs to be
achieved by the test. It is a guideline for when to stop the testing—for when
it is “good enough.” It is a description of what needs to be in place before the
work in the test level can be said to be finished.

Component testing

 100% statement coverage

 95% decision coverage

 No known faults

Integration testing (both for components and systems)

 90% parameter coverage

 60% interface coverage

 No known faults

System testing

 90% requirement coverage

 100% equivalence class coverage for specific requirements

 No known failures of criticality 1 or 2

 Stable number of failures per test hour for more than 20 test hours

Acceptance testing

 100% business procedure coverage

 No known failures of criticality 1


##### 4.3 Degree of independence

The degree of independence increases with the “distance” between the
producer and the tester. These degrees of independence in testing have been
defined:

1. The producer tests his or her own product

2. Tests are designed by another nontester team member

3. Tests are designed by a tester who is a member of the development
team

4. Tests are designed by independent testers in the same organization

5. Tests are designed by organizationally independent testers (consultants)

6. Tests are design by external testers (third-party testing)

##### 4.4 Techniques to use



##### 4.5 Extent of reuse

##### 4.6 Environments

##### 4.7 Automation

##### 4.8 Measurements

##### 4.9 Confirmation and regression testing

#### 5. Incident management

#### 6. Configuration management of testware

#### 7. Test process improvement activities

# Project test plan (or Master test plan or test approach)

The master test plan should be produced by the
person responsible for testing on the project, ideally a test manager. The level
test plans should be produced by the stakeholder(s) carrying the appropriate
responsibility. This could be anybody from a developer planning a component
test to the test manager planning the system or acceptance test.

## Stakeholder Information
### All 
Test object = scope of the test for each level
Involvement in the testing activities
Contribution to the testing activities
Relevant testing deliverables (get/produce)
### Management
Business justification and value of testing
Budget and schedule
Test quantity and quality
### Development
Expectation concerning delivery times
Entry criteria for deliverables
### Test team
Test levels
Schedule
Test execution cycles
Suspension criteria and exit criteria
### Customer 
Test quantity and quality

# Level test plan
A level test plan documents a detailed approach to a specific test level, for
example a component test or acceptance test. The level test plan describes
the implementation of the master test plan for the specific level in even more
precise detail


https://github.com/tuyenlq2007/java/wiki/Level-Test-Plan