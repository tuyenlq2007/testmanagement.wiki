# Spec-Based Testing

###  Equivalence partitioning and boundary value analysis
###  (Domain analysis—not part of the ISTQB syllabus)
###  Decision tables
###  Cause-effect graph
###  State transition testing
###  Classification tree method
###  Pairwise testing
###  Use case testing
###  (Syntax testing—not part of the ISTQB syllabus)

# Experienced-Based Testing

+long-time, most complex, including many filters. Doing all steps, functions => decrease level

+Real-time, concurrent actions in many machines or repeat actions

+Overnight, overday

###  Errorguessing
###  Checklist-based
###  Exploratory testing
###  Attacks

# How to perform a unit test of your PL/SQL code

Using temporary table and the insert to the table is automatically generated in PL/SQL code.

#Dynamic Analysis
Dynamic analysis is the process of evaluating a system or a component based
upon its behavior during execution.

There are two aspects of dynamic analysis, namely:

 Dynamic—Code is being executed

 Analysis—Finding out about the nature of the object and its behavior

Dynamic analysis cannot be done without tool support. Chapter 9 discusses
the testing tool types.

### Memory handling and memory leaks
Memory handling is concerned with allocation, usage, and deallocation of
memory.

The tools can detect memory leaks, where memory is gradually being
filled up during extended use. This happens if we keep on allocating memory
in the program and forget to deallocate memory when we no longer need it. If
a program with a memory leak keeps on running we can end up with no more
available memory. This will cause a failure.

Memory is automatically deallocated when the program execution stops;
this is one of the reasons why memory leaks are not always detected during
dynamic testing. When we test we rarely run the program for longer periods,
as it might be run in real life.

The advantage of dynamic analysis in connection with memory leaks is
that the analysis can detect the possibility of memory leaks long before they
actually happen.

### Pointer handling

### Coverage analysis
### Performance analysis
All too many products have no or insufficient performance requirements and
turn out to be unable to cope with real-life volumes and loads. Performance
analysis aims at measuring the performance of a product under the controlled
circumstances before the product is released.

It is much better to get these aspects tested before the product breaks
down when the first set of users starts using it. Tools may be used to measure
what the performance is under given circumstances.

The performance testing tools can provide very useful reports based on
collected information, often in graphical form. The tools can provide information
about “bottle neck” areas relatively inexpensively before the product hits the
real world.

Some companies have specialized in performance testing and will test
products using these tools. This is a very useful alternative to investing in the
tools yourself.


# QUESTIONS

1. Why is it a good idea to use test techniques?

2. What is the other, perhaps more common, name for specificationbased
testing techniques?

3. What is the basic idea in equivalence partitioning?

4. Why may equivalence partitioning reduce the number of test cases?

5. What is boundary value analysis?

6. What are the coverage elements for equivalence partitioning and
boundary value analysis?

7. What should happen to invalid values?

8. Where do we find most faults in connection with equivalence
partitioning and boundary value analysis?

9. When is domain analysis used?

10. What are the four points defined in domain analysis?

11. What are the coverage elements for domain analysis?

12. How many columns does a decision table have depending on the
number of input conditions?

13. What is the coverage element for decision tables?

14. How can you fill in a decision table?

15. What is one of the main application areas for decision tables?

16. What is a cause-effect graph?

17. How is cause-effect graph coverage defined?

18. What are the building blocks of a cause-effect graph?

19. What does an arch mean in a cause-effect graph?

20. What does a transition consist of?

21. What is the coverage measure for state transition testing?

22. What is the lowest coverage level in state transition testing?

23. What should be tested on top of the cases dictated by the coverage?

24. What is the main difficulty with state machines?

25. What are the two types of notes in a classification tree?

26. What are the two rules that must be observed when a classification
tree is constructed?

27. With what does a classification tree end?

28. What is the coverage element for a classification tree?

29. What should be considered input in a classification tree?

30. When can pairwise testing be used?

31. What is the coverage element in pairwise testing?

32. What characterizes an orthogonal array?

33. How can an orthogonal array be described?

34. What is the Allpairs algorithm?

35. What is the weakness of pairwise testing?

36. What is a use case?

37. How can a use case be the basis for testing?

38. What is syntax testing used for?

39. Who have defined a notation form for syntax?

40. How can you define invalid syntaxes?

41. What is structure-based testing also known as?

42. How should structure-based testing be used in relation to
specification-based?

43. From where must the expected results be derived in structural
testing?

44. How does a basic block end?

45. What is a statement?

46. How is statement coverage defined?

47. What is decision testing?

48. How is decision coverage defined?

49. What is a condition?

50. How is condition coverage defined?

51. How many test cases do we usually need to get 100% condition
coverage for one decision?

52. How many test cases do we need to get 100% branch condition
combination coverage for one decision?

53. What is an optimized expression?

54. What is done when designing test cases for modified condition
decision testing?

55. What is a loop?

56. What is a LCSAJ?

57. How do we find the LCSAJs in a component?

58. What are the main pitfalls when working with loops?

59. What is path testing?

60. What should, for example, be tested in path testing?

61. What causes path testing to be very difficult?

62. At which test level(s) is intercomponent testing used?

63. What is the measure for the number of calls made to a specific
function?

64. What is a taxonomy?

65. Where can examples of defect taxonomies be found?

66. What can fault injection be used for?

67. What is important in connection with fault injection and mutation
testing?

68. What is the basis for experience-based testing?

69. What do we especially need to do in errorguessing?

70. What characterizes exploratory testing?

71. What are the three degrees of exploratory testing?

72. What is important during exploratory testing?

73. What are the weaknesses of exploratory testing?

74. How can exploratory testing (maybe) be enhanced?

75. What are we looking for in attack testing?

76. What is static analysis?

77. What is a control flow graph?

78. What can control flow analysis find?

79. What is the normal life cycle for a variable?

80. What is p-use and c-use?

81. How can coverage for data flow testing be measured?

82. What may be a problem with data flow testing?

83. What are complexity measures used for?

84. What are the advantages of coding standards?

85. What are the name and the definition of the most used complexity
measure?

86. When should we look at the code as perhaps being too complex?

87. How can we get an overview of a Web site?

88. How is the test effort connected to the “shape” of a Web site?

89. When can we stop monitoring Web sites?

90. What is fan-in and fan-out?

91. What is dynamic analysis?

92. What is a memory leak?

93. What may go wrong with pointers?

94. What is coverage?

95. How can a performance problem be reported?

96. Which test techniques is the best?

97. What is the subsumes order of test techniques?

98. Which test technique is better than none?

99. Which technique does G.J. Meyers recommend as the first one to
use?

100. How is the effectiveness of a test after, say, three months in
production calculated?