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
