Lists of risks

#### A Generic Risk List
**- Complex: anything disproportionately large, intricate, or convoluted.**

**- New: anything that has no history in the product.**

**- Changed: anything that has been tampered with or "improved".**

**- Upstream Dependency: anything whose failure will cause cascading failure in the rest of the system.**

**- Downstream Dependency: anything that is especially sensitive to failures in the rest of the system.**

**- Critical: anything whose failure could cause substantial damage.**

**- Precise: anything that must meet its requirements exactly.**

**- Popular: anything that will be used a lot.**

**- Strategic: anything that has special importance to your business, such as a feature that sets you apart from the competition.**

**- Third-party: anything used in the product, but developed outside the project.**

**- Distributed: anything spread out in time or space, yet who elements must work together.**

**- Buggy: anything known to have a lot of problems.**

**- Recent failure: anything with a recent history of failure.**

Which functionality is most important to the project's intended purpose?

Which functionality is most visible to the user?

Which functionality has the largest safety impact?

Which functionality has the largest financial impact on users?

Which aspects of the application are most important to the customer?

Which aspects of the application can be tested early in the development cycle?

Which parts of the code are most complex, and thus most subject to errors?

Which parts of the application were developed in rush or panic mode?

Which aspects of similar/related previous projects caused problems?

Which aspects of similar/related previous projects had large maintenance expenses?

Which parts of the requirements and design are unclear or poorly thought out?

What do the developers think are the highest-risk aspects of the application?

What kinds of problems would cause the worst publicity?

What kinds of problems would cause the most customer service complaints?

What kinds of tests could easily cover multiple functionalities?

Which tests will have the best high-risk-coverage to time-required ratio?

####A Risk Catalogue for installation

1. Wrong files installed

 o temporary files not cleaned up
 
 o old files not cleaned up after upgrade
 
 o unneeded file installed
 
 o needed file not installed
 
 o correct file installed in the wrong place
 
2. Files clobbered

 o older file replaces newer file
 
 o user data file clobbered during upgrade
 
3. Other apps clobbered

 o file shared with another product is modified
 
 o file belonging to another product is deleted
 
4. HW not properly configured

 o HW clobbered for other apps
 
 o HW not set for installed apps
 
5. Screen saver disrupts install

6. No detection of incompatible apps

 o apps currently executing
 
 o apps currently installed
 
7. Installer silently replaces or modifies critical files or parameters

8. Install process is too slow

9. Install process requires constant user monitoring.

10. Install process is confusing

 o UI is unorthodox
 
 o UI is easily misused
 
 o Messages and instructions are confusing
 
####Product size risks

Estimated size of the product in LOC or FP? 

Degree of confidence in estimated size estimate? 

Estimated size of product in number of programs, files, transactions? 

Percentage deviation in size of product from average for previous products? 

Size of database created or used by the product? 

Number of users of the product? 

Number of projected changes to the requirements for the product? 
 Before delivery? 
 After delivery? 

Amount of reused software? 


####Business impact risks

Affect of this product on company revenue? 

Visibility of this product by senior management? 

Reasonableness of delivery deadlines? 

Number of customers who will use this product and the consistency of their needs relative to the product? 

Number of other products/systems with which this product must be interoperable? 

Sophistication of end users? 

Amount and quality of product documentation that must be produced and delivered to the customer? 

Governmental constraints on the construction of the product? 

Costs associated with late delivery? 

Costs associated with a defective product? 


####Customer related risks

Have you worked with he customer in the past? 

Does the customer have a solid idea of what is required? 

Has the customer taken the time to write this down? 

Will the customer agree to spend time in formal requirements gathering meetings to identify project scope? 

Is the customer willing to establish rapid communication links with the developer? 

Is the customer willing to participate in reviews? 

Is the customer technically sophisticated in the product area? 

Is the customer willing to let your people do their job that is, will the customer resists looking over your shoulder during technically detailed work? 

Does the customer understand the software engineering process? 