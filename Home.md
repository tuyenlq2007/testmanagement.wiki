#1. TEST AUTOMATION MANAGEMENT 

http://www.softwareqatest.com/qatweb1.html

http://www.hcmc-stc.org/blog/lesson-learn-for-selenium	

http://java-source.net/open-source/testing-tools

http://www.opensourcetesting.org/functional.php

###1.1 JAVA

	Fitnesse

	Jenkins

	AutoIt v3

	Jemmy

	Sikuli
        
	
more:
        Spock

	Geb

	http://www.gallop.net/blog/pragmatic-test-automation-with-geb/

	Geb:

	http://www.gebish.org/

	Spock:

	http://spockframework.github.io/spock/docs/1.0/index.html	
	
	
### 1.2 PYTHON

        Robot

Set up a critical test automation strategy for continuous delivery and continuous testing to control the regression testing execution and perform additional testing that would be difficult to do manually.
It allows to decrease testing period and to release human resources, increase testing quality and detect defect early

Build up many test automation frameworks by Java, Python, Vb as integrated system that sets the rules of automation of specific products. These systems integrate the function libraries, test data sources, object details and various reusable modules to simplify the automation effort for many approaches of testing: UI testing, Web UI testing, BackEnd Service testing, DB testing, Mobile Testing...

These automation systems are software development collaboration tools that enable customers, PMs, Analysts, testers, and programmers to learn what their software should do, and to automatically compare that to what it actually does.  
Also enable PMs, Analysts review TestCases and Add or Update Testcases.  THAT INCREASES THE QUALITY. And the most important, Failed tests are researched immediately by PM, Analyst, DEV and Test teams without waiting for Bugs Report from Test Team.

They also have been integrated into Continuous Integration tool (GIT, CruiseControl…) and All tests are auto-executed every night, So Test team does not have to manually start or execute tests, which releases significant time resources.

Uphold the abstract designs, assumptions, concepts and tools inside frameworks to overreach the low cost for maintenance. If there is change to any test case then only the test case file needs to be updated and the driver Script and startup script will remain the same. Ideally, there is no need to update the scripts in case of changes to the application.




	
#2. TEST MANAGEMENT

As the the ambassador of testing, ... do the actions of planning and directing the test assignment to success and also ... is the link between the test team and the development team and between the test team and higher management. All testing activities has been done in close cooperation with project manager, release managers, board of directors and the most important with users.

Put forward the test planning process as to define the objectives of the testing and choose the necessary test strategies among the possible approaches to the testing ex: Analytical—Using for example a risk analysis as the basis, or Consultative—Using technology guidance or domain experts, or Heuristic—Using exploratory techniques or Regression-averse—Using automation and reuse of scripts.

To rein the planned activities staying in control by metrics and measurement and also making necessary corrections to the plan when it no longer reflects the reality..

To train and to coach test team from ... to ... new test case design techniques for example: Specification-Based Techniques, Risk-Based Testing Techniques, Experience-Based Testing Techniques. And techniques for working with poor requirement to boot.

##2.1 Test policy

1)	Training about test approach and test process

2)	Review job -> fail -> re-KT -> fail -> move to smaller project

3)	Peer working

4)	Test process model

TEST Policy example

OneNotes

1. Start here
	Quick link: App, Env, Reg...

	
2. Team: Responsibility, Process

3. Active Projects

4. Team Development: Reference, Knowledge Transfer

5. Production

6. QA Environment

7.Project#1

	Work break down

8. Project#2

9.Project#3


##2.2) Test planning process

###2.2.1) Work breakdown.

•Obtain user stories, requirements, functional design, internal design specifications, or other available/necessary information

•Obtain budget and schedule requirements

•Determine project-related personnel and their responsibilities, reporting requirements, required standards and processes (such as release processes, change processes, etc.)

•Determine project context, relative to the existing quality culture of the product/organization/business, and how it might impact testing scope, approaches, and methods.

•Identify the application's higher-risk and more important aspects, set priorities, and determine scope and limitations of tests.

•Get info of DA model, tables, batch sql, conditions, loop…Clarifying requirement and batch techniques. Raise problem in ISSUE report


###2.2.1.1). Walkthrough Requirement expression
For agile projects, which may be more amenable to changing requirements, detailed documented requirements may not be needed. However some type of documented specfications are still important, in the form of user stories or something similar.

Considerations can include:

•Which functionality is most important to the project's intended purpose?

•Which functionality is most visible to the user?

•Which functionality has the largest safety impact?

•Which functionality has the largest financial impact on users?

•Which aspects of the application are most important to the customer?

•Which aspects of the application can be tested early in the development cycle?

•Which parts of the code are most complex, and thus most subject to errors?

•Which parts of the application were developed in rush or panic mode?

•Which aspects of similar/related previous projects caused problems?

•Which aspects of similar/related previous projects had large maintenance expenses?

•Which parts of the requirements and design are unclear or poorly thought out?

•What do the developers think are the highest-risk aspects of the application?

•What kinds of problems would cause the worst publicity?

•What kinds of problems would cause the most customer service complaints?

•What kinds of tests could easily cover multiple functionalities?

•Which tests will have the best high-risk-coverage to time-required ratio?

•	Complex: anything disproportionately large, intricate, or convoluted.

•	New: anything that has no history in the product.

•	Changed: anything that has been tampered with or "improved".

•	Upstream Dependency: anything whose failure will cause cascading failure in the rest of the system.

•	Downstream Dependency: anything that is especially sensitive to failures in the rest of the system.

•	Critical: anything whose failure could cause substantial damage.

•	Precise: anything that must meet its requirements exactly.

•	Popular: anything that will be used a lot.

•	Strategic: anything that has special importance to your business, such as a feature that sets you apart from the competition.

•	Third-party: anything used in the product, but developed outside the project.

•	Distributed: anything spread out in time or space, yet who elements must work together.

•	Buggy: anything known to have a lot of problems.

•	Recent failure: anything with a recent history of failure.

###2.2.2) Define Test Approach

•	Determine test approaches and methods – unit(review code), mockupdata , sql verify source-temp, sql verify target-GUI, automation.

•	Determine test environment requirements (hardware, software, configuration, versions, communications, etc.)

•	Determine testware requirements (automation tools, coverage analyzers, test tracking, problem/bug tracking, etc.)

•	Determine test input data requirements

•	Identify tasks, those responsible for tasks, and labor requirements

•	Set initial schedule estimates, timelines, milestones where feasible.

•	Determine, where appropriate, input equivalence classes, boundary value analyses, error classes

•	Prepare test plan document(s) and have needed reviews/approvals

•	Write test cases or test scenarios as needed.

•	Have needed reviews/inspections/approvals of test cases/scenarios/approaches.

•	Obtain/install/configure software releases

•	Perform tests

•	Evaluate and report results

•	Track problems/bugs and fixes

•	Retest as needed

•	Repeat test-cycle

•	Maintain and update test plans, test cases, test environment, and testware through life cycle



###2.2.3). Define Test Technique: Experienced-Based, Risked-Based, UserStory-Based, Spec-Based Testing
####Step 1. Spec-Based: Equipvelance Class and Boundary
####Step 2. Risked-BasedFind the high intensive and high effect scenario
####Step 3. UserStory-Based: **Find the user story with high intensive and high effect depending on history using of users: for example from production app, from history data , from production DB data, from history defect**
####Step 4. Experienced-Based: high-priority testing

+error guessing based on history defects

+high intensive, high effect 

+long-time, most complex, including many filters. Doing all steps, functions => decrease level

+Real-time, concurrent actions in many machines or repeat actions

+Overnight, overday


##2.3. Test Progress Monitoring and Control

Control Requirement/Change Requirement

Transfer and Back Transfer

Many rounds test (> 13 cycles)

Rotate test resources in very functions for new round

Get feedback face to face meeting from junior members

Fire process

Peer working on job

Break down and Priority ALL functional and ALL non-functional: Priority the risks => Detail the plan, design priority testcases, detail testcases (In agile: should not detail testcases just concentrate to Experience Based Testing) 50% defects relating to Tester not clear about functions

• Clarifying meaning every functions: Trace matrix, request training, meeting minutes..

• Consult tester to be senior and weekly reviewing their Test Techniques

• Raise all issue: No data found, different behaviour

• Expected Users work in QA env

• All members are testers

• Priority of Prepare TestData

• Pilot manual and Importance of prepare stable automation regression test

• Re-produce wrong behavior from analyzing automation results

• 13 testing round

• Hire Senior DBA, Senior Dev in QA

**Assign task**

 Request breaking down many small tasks

 Request estimation

 Request solution

 Double check report

**Clarifying Process with PM**

 MUST HAVE UNIT TEST

 QA MUST JOIN IN ALL MEETING WITH PM/DEV/CUSTOMER

 MUST REVIEW REQUIREMENT (PROTOTYPE APPROVED BY USERS)

 MANAGE CHANGE REQUEST

**Clarifying technical logic with DEV/ ONSORE QA and PM**

 Clarify with DEV/BA all clear requirement

 Clarify with DEV/BA all unclear requirement

 CLARIFY WITH PM about UNCLEAR REQUIREMENT

**REVIEW**

 TM/DEV/PM must have meeting to review knowledge of QA before testing

 All teams review Requirement and testcases of one team (Review meeting)

 Team working in project must present requirement and testplan/testcases for all teams reviewing

 After 1 round testing , all teams will review testresults of that team

**TestPlan and Estimation**
 Clarifying all cases to test 1scenario = 4 usecase, 1 usecase = 4 testcases.

 For Change Request, make sure Regression testcases cover all cases not affected by CR

 Raise all cases to test to PM and also cases can test and can’t test before lack of Replica Production ENV for test

 If can’t test some cases in TestENV must create ENV for test this cases, or DO TESTING IN PRODUCTION FIND DEFECTS BEFORE USER FOUND BUT MUST COVER 30% (ALL CRITICAL DEFECTS) IN QA ENV

**Increase testing cycle and rotate resources**

 Increase testing cycle: from 4 rounds to 10 rounds before golive.

 Rotate resources every cycle.

 Automation test in many days, in month, quarterly with Replica Real Database, with many different condition, cases Conduct 1 or 2 UAT after every Iteration

 UAT in ATG env	

###2.3.1. Presenting the Measurements

###2.3.1.1.  Measurements about Quality

A standard definition of the quality of a product is the degree
to which the product fulfills the expectations the customers
and users have for it.

The better the requirements, expectations, and implied needs
are known, understood, and documented, and the better these
specifications are, the easier it is for the developers to produce a
satisfactory product and the easier it is for testers to test it. This
applies both for sequential, iterative, and agile development.

####2.3.1.1.1. Quality Attributes for Test Analysts

breaks the functionality attribute into the following subattributes:

** Suitability**

In suitability testing we test the requirements or needs concerned with the
presence and appropriateness of a set of functions for specified tasks and user
objectives. In other words we determine whether the software is suitable for
helping the user execute his or her intended tasks.

**The very short story about what detailed suitability could concern is:**

 Data availability (i.e., how do we get data, both in terms of background
or reference data and/or data from other system information
and in terms of data input and change facilities and the associated
levels of data validations)

 Data handling (i.e., what is data used for, for example, as event-driven
interrupts or signals and—not least: calculations, actions, and so forth
based on data and other input)

 Result presentation (i.e., output facilities, for example, in terms of
windows and reports)

** Accuracy**

In accuracy testing we test the requirements or needs concerned with the
product’s ability to provide the right or agreed upon results or effects.

A more detailed accuracy specification could concern:

 Algorithmic accuracy: Calculation of a value from other values and
the correctness of function representation

 Calculation precision: Precision of calculated values

 Time accuracy: Accuracy of time related functionality

 Time precision: Precision of time related functionality

Accuracy requirements are often implied. _**If in doubt about these attributes**_
_**during testing it is better to ask, rather than to assume**_, especially if you
are not an absolute domain expert.


** Interoperability**

In interoperability testing we test the requirements or needs concerned with
the ability of our software system to interact with other specified systems.
No software system stands alone; it will always have to interact with other
systems in the intended deployment environment, such as hardware, other
software systems like operating systems, database systems, browsers, and bespoken
systems, external data repositories, and network facilities.

The interoperability attributes are concerned with the specifications of all
the interfaces the software system has to the external world at the time of
deployment.

Detailed interoperability could concern:

 Inbound interoperability: Ability to use output from standard, third party, or in-house products as input

 Outbound interoperability: Ability to produce output in the format used by standard, third-party, or in-house products

 Spawnability: Ability to activate other products

 Activatability: Ability to be activated by other products

** Security**

Detailed security could be concerning:

 Activity auditability: Log facilities for activities, actors, and so forth

 Accessability: Access control mechanisms

 Self-protectiveness: Ability to resist deliberate attempts to violate access control mechanisms

 Confinement: Ability to avoid accidental unauthorized access to facilities outside the application

 Protectiveness: Ability to resist deliberate attempts to access unauthorized facilities outside the application

 Data integrity: Protection against deliberate damage of data

 Data privacy: Protection of data against unauthorized access

####2.3.1.1.2. Quality Attributes for Technical (nonfunctional ) Test Analysts

standard for nonfunctional quality attributes

memory management, performance/
stress, procedure, reliability, security,
interoperability, usability, portability,
compatibility, maintainability, recovery,
installability, configuration, disaster
recovery, conversion

**The testing of the nonfunctional quality attributes must be executed in a realistic environment reflecting the specified circumstances**

This can be in terms of, for example, hardware, network, other systems, timing, place, load
patterns, and operational profiles.
An operational profile is a description of:

 How many

 Of which user groups

 Will use what parts of the system

 When

 How much and/or how often


**Technical Security Testing**

Detailed security attributes may be:

 Activity auditability: Log facilities for activities, actors, and so on

 Accessability: Access control mechanisms

 Self-protectiveness: Ability to resist deliberate attempts to violate access control mechanisms

 Confinement: Ability to avoid accidental unauthorized access to facilities outside the application

 Protectiveness: Ability to resist deliberate attempts to access unauthorized facilities outside the application

 Data integrity: Protection against deliberate damage of data

 Data privacy: Protection of data against unauthorized access

technical security testing is about finding out if the system is able to withstand threads to the data.
Data can be jeopardized in a number of ways, typically:

 Read to obtain other valuables (e.g., credit card numbers or sensitive data)

 Copied for use without paying (e.g., music or entire products)

 Added for harmful effects (e.g., viruses or access requests)

 Changed (e.g., sensitive information or code instructions)

 Deleted (e.g., data)


###2.3.1.2. Measurements about Reliability Testing

Maturity is the frequency of failures as a result of faults in the software.
A product’s expected maturity is often expressed in terms of

 Mean time between failures (MTBF)

 Failures per test hour

 Failures per production time (typically months)

 Failures per number of transactions

_**For testing completion criteria we may have reliability goals like:**_
_**The testing can stop when less than one failure of severity 1 has been found**_
_**during 20 hours of testing on average over at least two weeks of testing.**_


Way to present reliability data is in an S-curve. Here the total number of failures found over time is plotted against time.

The figure shows an S-curve for the total number of failures for each test
week. The expected number of failures after 10 weeks’ testing is 100. So far it
looks as if the pattern of failures found follows the expectations.

S-curves are often used to determine when to stop the test. They are also
useful for predicting when a reliability level will be reached. Furthermore,
S-curves may be used to demonstrate the impact on reliability of a decision to
deliver the software NOW!



###2.3.1.3.  Measurements about progress

####2.3.1.3.1.    Of test planning and monitoring:

Tasks commenced

Task completed

####2.3.1.3.2.    Of test development:

Number of specified and approved test procedures

Relevant coverages achieved in the specification, for example, for code structures, requirements, risks, business processes

Other tasks completed

####2.3.1.3.3.    Of test execution and reporting:

Number of executed test procedures (or initiated test
procedures)

Number of passed test procedures

Number of passed confirmation tests

Number of test procedures run as regression testing

Other tasks completed

####2.3.1.3.4.    Of test closure:

Tasks completed

For each of these groups we can collect measurements for:


Time spent on specific tasks both in actual working hours and elapsed time

Cost both from time spent and from direct cost, such as license fees

###2.3.1.4.  Measurements about coverage:

 Number of coverage elements covered by the executed test procedures code structures covered by the test

###2.3.1.5.  Measurements about incidents:

 Number of reported incidents

 Number of incidents of different classes, for example, faults, misunderstandings, and enhancement requests

 Number of defects reported to have been corrected

 Number of closed incident reports

###2.3.1.6.  Measurements about confidence:

 Subjective statements about confidence from different stakeholders