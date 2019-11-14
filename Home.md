Why we lost defects?

+test cases from historical defects, external jira.

+create data at boundaries.

+verify related fields and related functions.

+explore remain process of functions

+invalid data

+alternative flow

+multiple data

+regression is the most important

Considerations can include: 

whereas a use case is typically a specific statement implied or derived from the requirement. 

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



1)en
https://archive.org/search.php?query=ESLpod

https://archive.org/details/ESLpod781

	http://tratu.soha.vn/dict/en_vn/Lay_off

https://secure3.eslpod.com/podcast/esl-podcast-781

2)security testing

theory 
	D:\Knowledge\sys\book\1st. Threats_Countermeasures.pdf

	https://en.wikipedia.org/wiki/Application_security

	https://en.wikipedia.org/wiki/Security_testing

framework

	https://www.owasp.org/index.php/The_OWASP_Testing_Framework

tool

	https://en.wikipedia.org/wiki/Category:Security_testing_tools

	https://www.owasp.org/index.php/Main_Page

	https://www.veracode.com/

		https://mobilesecuritywiki.com/

3)en ytube: test manangement

profile (..q&a/llearned/htlong)

4)en ytube: voa speak

5)run

6)htri



#0. Lesson learned

Manager is consultant and coacher, leaders make decision in projects

#Get User logging to major functional needs to be tested.

#The automated testing tool drove the testing effort.
Often, when a new tool is used for the first time on a testing program, more time is spent on automating test scripts than on actual testing. Test engineers may be eager to automate elaborate scripts, but may lose sight of the real goal, which is to test the application.

Keep in mind that automating test scripts is part of the testing effort, but doesn't replace the testing effort. Not everything can or should be automated. It's important to evaluate which tests lend themselves to automation. For example, only automate tests that are run many times, 

###Daily CheckOut run on production: very important

such as "smoke" (build verification) tests, regression tests, and mundane tests (tests that include many simple and repetitive steps). Also, automate tests that would be impossible (or prohibitively expensive) to perform manually, such as simulating 1,000 multiple-user accesses.

###Regression high priority than new function

###Get user log for understand user story and high priority function

###Daily status meeting for review resources performance
Review tester knowledge about requirement
Move if not matching the expected

###Divide and Rotate resources
TestDesign
Tester
Automation Tester

###In Scope matrix and not in scope
Function
Non-function
Related software or component: need to regression test
Regression Testing in ATG as comparison with Production

###Software reliability
Defect metric/density fall down by time, by build
Meet Expected failures: expected defects/testing effort, expected defects/percentage testcases coverage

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


#Definition


A requirement is typically a general statement, whereas a use case is typically a specific statement implied or derived from the requirement. A requirement may map to multiple use cases. A scenario might be a set of background assumptions that put a use case in context, or it might be grouping of use cases.

Here is a contrived example. The requirement is to provide an API that converts a CSV file into a tab-separated file. A scenario might be, "John is a Java developer who deals with potentially large CSV files that are sometimes empty." A use case might be "If the input file is empty, the output file will also be empty" or "The API does not run out of memory while processing a 500Gb file".

	
#2. TEST MANAGEMENT

As the the ambassador of testing, ... do the actions of planning and directing the test assignment to success and also ... is the link between the test team and the development team and between the test team and higher management. All testing activities has been done in close cooperation with project manager, release managers, board of directors and the most important with users.

Put forward the test planning process as to define the objectives of the testing and choose the necessary test strategies among the possible approaches to the testing ex: Analytical—Using for example a risk analysis as the basis, or Consultative—Using technology guidance or domain experts, or Heuristic—Using exploratory techniques or Regression-averse—Using automation and reuse of scripts.

To rein the planned activities staying in control by metrics and measurement and also making necessary corrections to the plan when it no longer reflects the reality..

To train and to coach test team from ... to ... new test case design techniques for example: Specification-Based Techniques, Risk-Based Testing Techniques, Experience-Based Testing Techniques. And techniques for working with poor requirement to boot.

##2.1 Test policy

The test policy holds the organization’s philosophy toward software testing.


The test strategy is
based on the policy. It
can have the scope of an
organizational unit or a
program (one or more
similar projects). It contains
the generic requirements
for the test for the
defined scope.


A master test plan is for a particular project. It makes the strategy operational
and defines the test levels to be performed and the testing within those
levels.


A level test plan is for a particular test level in a particular project. It provides
the details for performing testing within a level.

The test policy must include:

1. Definition of testing

The definition of testing is a brief statement formulating the overall purpose
of the test in the organization.

“Activity to provide information about the quality of the products”
“A tool box for minimization of the product risks”

2. Test Policy:The testing process to use

The testing process is an overview of the activities to be performed

ex: “Development and execution of a test plan in accordance with departmental
procedures and user requirements found on the intranet”

3. Test Policy: Evaluation of testing

The evaluation of testing is the measurement to be made in order for the quality
of the testing to be determined.

ex: 

“The number of failures reported by the field is measured every three
months.”

“The cost of the fault correction done after release is measured.”

ref: 

  http://istqbexamcertification.com/what-is-the-cost-of-defects-in-software-testing/

  https://www.isixsigma.com/industries/software-it/defect-prevention-reducing-costs-and-enhancing-quality/
  
“The customer satisfaction is measured once a year by means of a questionnaire
sent out to 200 selected customers.”

4. Test Policy: Quality targets

The quality targets to be achieved should be expressed so that the measurements
can be used to see if we reach the goals.

Examples are:

“No more than one high severity fault per 1,000 lines of delivered code to
be found in the first six months of operation.”

“The overall effectiveness of the test must be over 98% after the first three
months in production.”

“The customers must not be reporting more than three severity 1 failures
during the first year of use.”

“The system must not have a breakdown lasting longer than 15 minutes
during the first six months in production.”


5. Test Policy: Approach to test process improvement

The organizational approach to test process improvement is the process to be
used for learning from experiences. This would often be the same as the organization's
general approach to software process improvement, but there might
be a specific policy for the testing process improvement.

example:

"lessonlearned"

“A postproject workshop where all the observations during the test process are
collected shall be held within the first month after turnover to production.”

“Failure reports shall be analyzed to determine any trends in the faults
found in system test.”

“The root cause shall be found for every severity 1 and 2 fault found during
testing, and improvement actions shall be determined.”





The test policy applies to all testing. The policy must cover all test targets.

This means that there must be a policy for:

 Testing new products

 Change-related testing

 Maintenance testing


1)	Training about test approach and test process

2)	Review job -> fail -> re-KT -> fail -> move to smaller project

3)	Peer working

4)	Test process model

TEST Policy example


http://rbcs-us.com/site/assets/files/1386/sample-test-policy.pdf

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

 Use risk analysis, along with discussion with project stakeholders, to determine where testing should be focused.
 Since it's rarely possible to test every possible aspect of an application, every possible combination of events, every dependency, or everything that could go wrong, risk analysis is appropriate to most software development projects. This requires judgement skills, common sense, and experience. (If warranted, formal methods are also available.) Considerations can include: 
whereas a use case is typically a specific statement implied or derived from the requirement.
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


####What's the big deal about 'requirements'? 

 Depending on the project, it may or may not be a 'big deal'. For agile projects, which may be more amenable to changing requirements, detailed documented requirements may not be needed. However some type of documented specfications are still important, in the form of user stories or something similar. For non-agile types of projects detailed documented requirements are usually needed. (Note that requirements documentation can be electronic, not necessarily in the form of printable documents, and may be embedded in code comments, or may be embodied in well-written test cases, wiki's, user stories, etc.) Requirements are the details describing an application's externally-perceived functionality and properties. Requirements are ideally clear, complete, reasonably detailed, cohesive, attainable, and testable. A non-testable requirement would be, for example, 'user-friendly' (too subjective). A more testable requirement would be something like 'the user must enter their previously-assigned password to access the application'. Determining and organizing requirements details in a useful and efficient way can be a difficult effort; different methods and software tools are available depending on the particular project. Many books are available that describe various approaches to this task, for either agile or non-agile contexts. (See the Softwareqatest.com Bookstore section's 'Requirements and User Stories' category.) 

Care should be taken to involve ALL of a project's relevant 'customers' in the requirements/user story process. 'Customers' could be in-house personnel or outside personnel, and could include end-users, customer acceptance testers, customer contract officers, customer management, future software maintenance engineers, salespeople, etc. Anyone who could later derail the success of the project if their expectations aren't met should be included if possible. In agile projects, a product owner is often considered the representative of all 'customers', but in some cases a single product owner may not be the best approach and it may be more appropriate to involve other stakeholders more directly. 

Organizations vary considerably in their handling of requirements specifications. In agile projects, some or all requirements may be embodied in user stories. In other projects the requirements may be spelled out in a document with statements such as 'The product shall.....'. 'Design' specifications should not be confused with 'requirements'. In some contexts it can be helpful to have design specifications (if any) traceable back to the requirements. 

In some organizations requirements may end up in high level project plans, functional specification documents, in design documents, user stories, or in other documents at various levels of detail. No matter what they are called, some type of documentation with specifications and related information will be useful to testers in order to properly plan and execute tests (manual or automated). Without such documentation, there will be no clear-cut way to determine if software is working as expected. 

If testable requirements are not available or are only partially available, useful testing can still be performed. In this situation test results may be more oriented to providing information about the state of the software and risk levels, rather than providing pass/fail results. A relevant testing approach in this situation may include approaches such as 'exploratory testing'. Many software projects have a mix of user stories, documented testable requirements, poorly documented requirements, undocumented requirements, and changing requirements. In such projects a mix of automated,scripted, and exploratory testing approaches may be useful. See the Softwareqatest.com 'Other Resources' page in the 'General Software QA and Testing Resources' section  for articles on exploratory testing, and in the 'Agile and XP Testing Resources' section  for articles on agile software development and testing.) 

'Agile' approaches require close interaction and cooperation between development teams and stakeholders/customers/end-users to iteratively develop requirements, user stories, etc. In the XP 'test first' approach developers create automated unit testing code before the application code, and these automated unit tests could essentially embody requirements. 


###What can be done if requirements are changing continuously? 
 Although changing requirements are considered an acceptable, or even expected, aspect of agile software development processes, this is a common problem for organizations where there are expectations that requirements can be pre-determined and remain stable. If these expectations are within a project context where they are reasonable, here are some approaches: 

•Work with the project's stakeholders early on to understand how requirements might change so that alternate test plans and strategies can be worked out in advance, if possible.

•It's helpful if the application's initial design allows for some adaptability so that later changes do not require redoing the application from scratch.

•If the code is well-commented and well-documented this makes changes easier for the developers.

•Use some type of rapid prototyping whenever possible to help customers feel sure of their requirements and minimize changes.

•The project's initial schedule should allow for some extra time commensurate with the possibility of changes.

•Try to move new requirements to a 'Phase 2' version of an application, while using the original requirements for the 'Phase 1' version.

•Negotiate to allow only easily-implemented new requirements into the project, while moving more difficult new requirements into future versions of the application.

•Be sure that customers and management understand the scheduling impacts, inherent risks, and costs of significant requirements changes. Then let management or the customers (not the developers or testers) decide if the changes are warranted - after all, that's their job.

•Balance the effort put into setting up automated testing with the expected effort required to refactor them to deal with changes.

•Try to design some flexibility into automated test scripts.

•Focus initial automated testing on application aspects that are most likely to remain unchanged.

•Devote appropriate effort to risk analysis of changes to minimize regression testing needs.

•Design some flexibility into test cases (this is not easily done; the best bet might be to minimize the detail in the test cases, or set up only higher-level generic-type test plans)

•Focus less on detailed test plans and test cases and more on ad hoc testing (with an understanding of the added risk that this entails).

If this is a continuing problem, and the expectation that requirements can be pre-determined and remain stable is NOT reasonable, it may be a good idea to figure out why the expectations are not aligned with reality, and to refactor an organization's or project's software development process to take this into account. It may be appropriate to consider agile development approaches (or to refactor the existing agile development approach). 


###What is Agile Software Development and how does it impact testing? 
 Agile Software Development generally refers to incremental, collaborative software development approaches that provide alternatives to 'heavyweight', documentation-driven, waterfall-type development practices. It grew out of such approaches as Extreme Programming, SCRUM, DSDM, Crystal, and other 'lightweight' methodologies. In 2001 a group of software development and test practitioners gathered to discuss lightweight methods and created the 'Agile Manifesto'  which describes the Agile approach values and lists 12 principles that describe Agile software development. In reality many organizations implement these principles to widely varying degrees (and with widely varying degrees of success) and still call their approach 'Agile'. 

 The impact of Agile approaches on software testing can also vary widely but often includes the following: 

•Requirements and documentation are often minimal and when present are often in the form of high-level 'user stories' and 'acceptance tests'. 

•Requirements can be added or changed often 

•Iterative development/test cycles ('sprints') are often in the range of 1-3 weeks. Both new functionality testing and regression testing (preferably automated) may occur within each iterative cycle. 

•Close collaboration between testers and developers, product owners and other team members 

•Short daily project status 'standup' meetings that include testers. 

•Common testing-related practices in agile projects may include test-driven development, extensive unit testing and unit test automation, API-level test automation, exploratory and session-based testing, continuous integration, UI test automation. 

•Testers may be heavily involved in fleshing out requirements details, including both functional and non-functional requirements. 



###2.2.2) Define Test Approach (implemetation of test strategy)

https://github.com/tuyenlq2007/testmanagement/wiki/1.2-TEST-STRATEGY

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

###What are 5 common problems in the software development process? 

poor requirements or user stories - if these are unclear, incomplete, too general, or not testable, there may be problems.

unrealistic schedule - if too much work is crammed in too little time, problems are inevitable.

inadequate testing - no one may know whether or not the software is any good until customers complain or systems crash.

misunderstandings about dependencies.

miscommunication - if developers don't know what's needed or stakeholders have erroneous expectations, problems can be expected.

###Why does software have bugs? 
miscommunication or no communication - as to specifics of what an application should or shouldn't do (the application's requirements).

software complexity - the complexity of current software applications can be difficult to comprehend for anyone without experience in modern-day software development. Multi-tier distributed systems, applications utilizing multiple local and remote web services, use of cloud infrastructure, data communications, enormous/distributed datastores, security complexities, and sheer size of applications have all contributed to the exponential growth in software/system complexity.
programming errors - programmers, like anyone else, can make mistakes.
dependencies among code modules, services, systems, other projects, etc may not be well understood, and may cause unexpected problems.

in some fast-changing business environments, continuously changing specifications may be a fact of life, thus introducing significant added risk. Agile software development approaches - if effectively implemented - can help mitigate this. See more about 'agile' approaches in Part 2 of the FAQ.
time pressures - scheduling of software projects is difficult at best, often requiring a lot of guesswork. When deadlines loom and the crunch comes, mistakes will be made.

 If there are too many unrealistic 'no problem's', the
 result may be bugs.
 
poorly designed/documented code - it's tough to maintain and modify code that is badly written or poorly commented/documented; the result is bugs. In many organizations management provides no incentive for programmers to write clear, understandable, maintainable code. In fact, it's usually the opposite: they get points mostly for quickly turning out code, and there's job security if nobody else can understand it ('if it was hard to write, it should be hard to read').

software development tools - IDE's, libraries, external apps/services, compilers, scripting tools, etc. often introduce their own bugs or are poorly documented, or have usability issues, resulting in added bugs.

### How can it be known when to stop testing? 
 This can be difficult to determine. Most modern software applications are so complex, and run in such an interdependent environment, that complete testing can never be done. Common factors in deciding when to stop are: 

•Deadlines (release deadlines, testing deadlines, etc.)

•Test cases completed with certain percentage passed

•Test budget depleted

•Coverage of code/functionality/requirements/user stories reaches a specified point

•Bug rate falls below a certain level

•Beta or alpha testing period ends


###How do distributed multi-tier environments affect testing? 
 Most current software being tested involves multi-tier and distributed applications which can be highly complex due to the multiple dependencies among systems, services, data communications, hardware, and servers. Thus testing requirements can be extensive. When time is limited (as it usually is) a focus on integration and system testing can be considered. Additionally, load/stress/performance testing may be useful in determining distributed application limitations and capabilities and where the limitations are. There are commercial and open source tools to assist with such testing. (See the 'Tools' section for web resources with listings that include these kinds of test tools.) 

###What kinds of testing should be considered?

black box testing - not based on any knowledge of internal design or code. Tests are based on requirements and functionality.

white box testing - based on knowledge of the internal logic of an application's code. Tests are based on coverage of code statements, branches, paths, conditions.

unit testing - the most 'micro' scale of testing; to test particular functions or code modules. Typically done by the programmer and not by testers, as it requires detailed knowledge of the internal program design and code. Not always easily done unless the application has a well-designed architecture with tight code; may require developing test driver modules or test harnesses.

API testing - testing of messaging/data exchange among systems or components of systems. Such testing usually does not involve GUI's (graphical user interfaces). It is often considered a type of 'mid-level' testing.

incremental integration testing - continuous testing of an application as new functionality is added; requires that various aspects of an application's functionality be independent enough to work separately before all parts of the program are completed, or that test drivers be developed as needed; done by programmers or by testers.

integration testing - testing of combined parts of an application to determine if they function together correctly. The 'parts' can be code modules, services, individual applications, client and server applications on a network, etc. This type of testing is especially relevant to multi-tier and distributed systems.

functional testing - black-box type testing geared to functional requirements of an application; this type of testing should be done by testers. This doesn't mean that the programmers shouldn't check that their code works before releasing it (which of course applies to any stage of testing.)

system testing - black-box type testing that is based on overall requirements specifications; covers all combined parts of a system.

end-to-end testing - similar to system testing; the 'macro' end of the test scale; involves testing of a complete application environment in a situation that mimics real-world use, such as interacting with a database, using network communications, or interacting with other hardware, applications, or systems if appropriate.

sanity testing or smoke testing - typically an initial testing effort to determine if a new software version is performing well enough to accept it for a major testing effort. For example, if the new software is crashing systems every 5 minutes, bogging down systems to a crawl, or corrupting databases, the software may not be in a 'sane' enough condition to warrant further testing in its current state.

regression testing - re-testing after fixes or modifications of the software or its environment. It can be difficult to determine how much re-testing is needed, especially near the end of the development cycle. Automated testing approaches can be especially useful for this type of testing.

acceptance testing - final testing based on specifications of the end-user or customer, or based on use by end-users/customers over some limited period of time.

load testing - testing an application under heavy loads, such as testing of a web site under a range of loads to determine at what point the system's response time degrades or fails.

stress testing - term often used interchangeably with 'load' and 'performance' testing. Also used to describe such tests as system functional testing while under unusually heavy loads, heavy repetition of certain actions or inputs, input of large numerical values, large complex queries to a database system, etc.

performance testing - term often used interchangeably with 'stress' and 'load' testing. Ideally 'performance' testing (and any other 'type' of testing) is defined in requirements documentation or QA or Test Plans.
usability testing - testing for 'user-friendliness'. Clearly this is subjective, and will depend on the targeted end-user or customer. User interviews, surveys, video recording of user sessions, and other techniques can be used. Programmers and testers are usually not appropriate as usability testers.

accessibility testing (sometimes called '508 testing', in reference to Section 508 of a U.S. federal law, covering government-related software systems), is a type of usability testing	oriented toward users with disabilites.

install/uninstall testing - testing of full, partial, or upgrade install/uninstall processes.

recovery testing - testing how well a system recovers from crashes, hardware failures, or other catastrophic problems.

failover testing - typically used interchangeably with 'recovery testing'

security testing - testing how well the system protects against unauthorized internal or external access, willful damage, etc; may require sophisticated testing techniques.

compatibility testing - testing how well software performs in a particular hardware/software/operating system/network/etc. environment.

exploratory testing - often taken to mean a creative, informal software test that is not based on formal test plans or test cases; testers may be learning the software as they test it.

ad-hoc testing - similar to exploratory testing, but often taken to mean that the testers have significant understanding of the software before testing it.

context-driven testing - testing driven by an understanding of the environment, culture, and intended use of software. For example, the testing approach for life-critical medical equipment software would be completely different than that for a low-cost computer game.

user acceptance testing - determining if software is satisfactory to an end-user or customer.

comparison testing - comparing software weaknesses and strengths to competing products.

alpha testing - testing of an application when development is nearing completion; minor design changes may still be made as a result of such testing. Typically done by end-users or others, not by programmers or testers.

beta testing - testing when development and testing are essentially completed and final bugs and problems need to be found before final release. Typically done by end-users or others, not by programmers or testers.

mutation testing - a method for determining if a set of test data or test cases is useful, by deliberately introducing various code changes ('bugs') and retesting with the original test data/cases to determine if the 'bugs' are detected. Proper implementation requires large computational resources.

###2.2.3). Define Test Technique: Experienced-Based, Risked-Based, UserStory-Based, Spec-Based Testing

https://github.com/tuyenlq2007/testmanagement/wiki/4.-Test-Techniques:

####Step 1. Spec-Based: Equipvelance Class and Boundary
####Step 2. Risked-BasedFind the high intensive and high effect scenario
####Step 3. UserStory-Based: **Find the user story with high intensive and high effect depending on history using of users: for example from production app, from history data , from production DB data, from history defect**
####Step 4. Experienced-Based: high-priority testing

+error guessing based on history defects

+high intensive, high effect 

+long-time, most complex, including many filters. Doing all steps, functions => decrease level

+Real-time, concurrent actions in many machines or repeat actions

+Overnight, overday


##2.2.4 Define 'test plan'? 

https://github.com/tuyenlq2007/java/wiki/Level-Test-Plan

https://github.com/tuyenlq2007/testmanagement/wiki/1.2.2.-Test-Plan

 A software project test plan is a document that describes the objectives, scope, approach, and focus of a software testing effort. The process of preparing a test plan is a useful way to think through the efforts needed to validate the acceptability of a software product. The completed document will help people outside the test group understand the 'why' and 'how' of product validation. It should be thorough enough to be useful but not so overly detailed that no one outside the test group will read it. The following are some of the items that might be included in a test plan, depending on the particular project: 

•Title

•Identification of software including version/release numbers

•Revision history of document including authors, dates, approvals

•Table of Contents

•Purpose of document, intended audience

•Objective of testing effort

•Software product overview

•Relevant related document list, such as requirements, design documents, other test plans, etc.

•Relevant standards or legal requirements

•Traceability requirements

•Relevant naming conventions and identifier conventions

•Overall software project organization and personnel/contact-info/responsibilities

•Test organization and personnel/contact-info/responsibilities

•Assumptions and dependencies

•Project risk analysis

•Testing priorities and focus

•Scope and limitations of testing

•Out of Scope

•Test outline - a decomposition of the test approach by test type, feature, functionality, process, system, module, etc. as applicable

•Outline of data input equivalence classes, boundary value analysis, error classes

•Test environment - hardware, operating systems, other required software, data configurations, interfaces to other systems

•Test environment validity analysis - differences between the test and production systems and their impact on test validity.

•Test environment setup and configuration issues

•Software migration processes 

•Software CM processes 

•Test data setup requirements 

•Database setup requirements

•Outline of system-logging/error-logging/other capabilities, and tools such as screen capture software, that will be used to help describe and report bugs

•Discussion of any specialized software or hardware tools that will be used by testers to help track the cause or source of bugs

•Test automation - justification and overview

•Test tools to be used, including versions, patches, etc.

•Test script/test code maintenance processes and version control

•Problem tracking and resolution - tools and processes

•Project test metrics to be used

•Reporting requirements and testing deliverables

•Software entrance and exit criteria

•Initial sanity testing period and criteria

•Test suspension and restart criteria

•Personnel allocation

•Personnel pre-training needs

•Test site/location

•Outside test organizations to be utilized and their purpose, responsibilties, deliverables, contact persons, and coordination issues

•Relevant proprietary, classified, security, and licensing issues.

•Open issues

•Appendix - glossary, acronyms, etc.

####2.2.4.1) Test Estimation

https://github.com/tuyenlq2007/testmanagement/wiki/2.-Test-Estimation

##2.3. Test Progress Monitoring and Control

https://github.com/tuyenlq2007/testmanagement/wiki/3.-Test-Progress-Monitoring-and-Control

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

###2.3.2. Evaluating Exit Criteria and Reporting

https://github.com/tuyenlq2007/testmanagement/wiki/1.3.-Test-completion-criteria