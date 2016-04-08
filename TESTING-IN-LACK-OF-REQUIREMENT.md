# Test Strategy:
•	Priority functional and non-functional: Priority the risks => Detail the plan, design priority testcases, detail testcases

•	Expected Users work in QA env

•	Priority of Prepare TestData

•	Importance of prepare stable automation regression test

# Assign task
	Request breaking down many small tasks

	Request estimation

	Request solution

	Double check report

# Clarifying Process with PM

	MUST HAVE UNIT TEST

	QA MUST JOIN IN ALL MEETING WITH PM/DEV/CUSTOMER

	MUST REVIEW REQUIREMENT (PROTOTYPE APPROVED BY USERS)

	MANAGE CHANGE REQUEST

# Clarifying technical logic with DEV/ ONSORE QA and PM

	Clarify with DEV/BA all clear requirement

	Clarify with DEV/BA all unclear requirement

	CLARIFY WITH PM about UNCLEAR REQUIREMENT

# REVIEW
	TM/DEV/PM must have meeting to review knowledge of QA before testing

	All teams review Requirement and testcases of one team (Review meeting)

	Team working in project must present requirement and testplan/testcases for all teams reviewing

	After 1 round testing , all teams will review testresults of that team

# TestPlan and Estimation
	Clarifying all cases to test 1scenario = 4 usecase, 1 usecase = 4 testcases.

	For Change Request, make sure Regression testcases cover all cases not affected by CR

	Raise all cases to test to PM and also cases can test and can’t test before lack of Replica Production ENV for test

	If can’t test some cases in TestENV must create ENV for test this cases, or DO TESTING IN PRODUCTION FIND DEFECTS BEFORE USER FOUND BUT MUST COVER 30% (ALL CRITICAL DEFECTS) IN QA ENV

# Increase testing cycle and rotate resources
	Increase testing cycle: from 4 rounds to 10 rounds before golive.

	Rotate resources every cycle.

	Automation test in many days, in month, quarterly with Replica Real Database, with many different condition, cases
Conduct 1 or 2 UAT after every Iteration

	UAT in ATG env

#Test Techniques:

## - Spec-Based Testing

## - Experienced-Based Testing

+long-time, most complex, including many filters. Doing all steps, functions => decrease level

+Real-time, concurrent actions in many machines or repeat actions

+Overnight, overday

## - How to perform a unit test of your PL/SQL code

Using temporary table and the insert to the table is automatically generated in PL/SQL code.

# Reference

https://developers.google.com/google-test-automation-conference/

http://www.mindtools.com/pages/article/newPPM_77.htm

# I Don't Test Often ... But When I Do, I Test in Production

•	Unit

•	Integration

•	Stress

•	Exhaustive testing ~ Failover modes

o	      Massive datasets, rapidly changing datasets

o	      Internet scale traffic

o	       Complex interaction and information flow

o	       Services

So, most of you guys are testers and probably have this reaction - let’s do more testing! 
But can we effectively simulate such a large- scale distributed system - and what’s more, can we predict every possible failure mode and encode it into our tests?

Today’s large internet systems have become too big and complex to just rely on traditional testing - but don’t get me wrong, all those types of testing I just mentioned have a very important place at Netflix, and we have some of the best test engineers in the business working on them.  
Test Predictable failures / potential problems: so we came up with the idea of deliberately triggering failures in production, to augment our more traditional testing.  By causing our own failures on a known schedule, we can be prepared to deal with their effects and test our assumptions in a predictable way, rather than having a fire drill when a “real” outage happens.

# Integration Test

•	Top Down

•	Bottom Up

•	Big Bang

Step 1: Create a Test Plan

Step 2: Create Test Cases and Test Data

Step 3: Once the one component have been integrated execute the test cases

Step 4: Fix the bugs if any and re test the code

Step 5: Repeat the test cycle until the all components have been successfully integrated

# Use of Stubs and Drivers in Integration Testing

While doing an Integration testing, if we don’t have all the modules ready and need to test a particular module which is ready then we use Stubs and Drivers.

Stubs and drivers are used for a Top down Integration testing and Bottom up Integration Testing.

For e.g.: If we have Modules X, Y and Z. X module is ready and we need to test it, but it calls functions from y and z (which are not yet ready). To test at such a module, we write a small dummy piece a code which Simulates Y and Z and which will return values for X. This piece of dummy code is called Stub in a Top down Integration Testing.

So Stubs are called Functions in Top down Integration.

Similar to the above: If we have Y and Z modules ready and x module is not ready, and we need to test Y and Z modules which accepts values from X, So to get the values from X We write a small piece of dummy code for X which returns values for Y and Z. So this piece of code is called Driver in Bottom up Integration testing.

So Drivers are calling Functions in Bottom Up Integration

# Post Release test ( Production test)
Test logs.

# Google test
Google's products release frequently, and that requires significant automated testing and "build-copping".

Many bugs identified, and engineers classified them as important, but few get fixed.

In the Findbugs fixit over 77% of the issues were marked as Should Fix or Must Fix

Why is it insufficient to show real bugs to engineers?

We need to start thinking like a product team, who want to drive certain user behavior. We must measure our success by how often the user achieves the goal. Good user experience is our job

Best automation tool report is A complete representation of the results of a test lets the engineer find the root cause more quickly.

# Test Multi-Platforms
•	You can’t test every platform out there

•	However, you can still get good coverage

o	Small and fast: Most regressions can be caught on the unit / emulator / sim level

o	Targeted: Run tests only on the platform they will most likely break on

o	Popularity: Test on the popular platforms more.

o	Keep a varied subset: 

	Choose a diverse set among the less popular platforms. 

	When you find a regression on such a platform, expand coverage.

•	Get consumers involved

o	Pool of BETA users with a wide array of platforms

o	Users bring a fresh perspective

•	Use a cross-platform test framework

# Business Requirements Analysis
What expectation from requirement: see TST-004-Test Management Basics (E)

## Requirements:
After defining use cases, we define other types of requirements – such as non-functional requirements, UI requirements, etc

## Function -> 1…n Features

### Function and Features
It is important to remember the distinction between product functions and product features.  Functions are the “product’s answer to the set of user tasks”; features are the “user tools” inherent in the product used to perform the functions (Wood, 1995).  Placing a telephone call is a function; the dial tone and the touch-tone keypad are features used to accomplish the function.  Product Types have different sets of functions, and each Model within a Type accomplishes its functions through potentially different features. 

### Features:
Once we understand user needs, we translate them into features – one or more features meet one or more user needs.
Features are descriptions of high-level product functionality. Usually a feature is something you’ll print on a detailed datasheet of your product – i.e. to share with your customers and prospective customers.

## Feature -> 1…n Use-case
### Use Cases:
We then derive one or more use cases from each feature. A use case defines how a user achieves a goal using our product.
Here’s how use cases are related to requirements:
Use cases are a way to document a specific type of requirement – called “Functional Requirements”. There are many benefits to using use cases to document functional requirements.
### Usecase -> 4-6 scenarios
### Scenario -> 4-6 Test-Case
### TestCase -> 1…n Dataset


#Work break down
Depending on the size of a project we break it down into one or more features. A feature is a piece of functionality that can be shipped in isolation without dependency on other features that may be worked on or that may be planned for the future.

For each feature we break down the steps into what we call "stories". There is a lot to say about stories so for simplicity reasons let me define them as a piece of functionality that is required to deliver the feature. However a single story often cannot be shipped in isolation. Some stories may be "technical stories" which are not even visible to the end user, e.g. "Refactor/extend the upgrade process".
###•	Stakeholder needs (In terms of Vision, or as Epics) – Organization/Capability level
###•	-> Features (Objectives, high level goals) – System level
###•	- >>Sub-features (optional, if possible to breakdown)
###•	->>>User Stories(User level goals) – Business user level
###•	->>>>Tasks – Development team level