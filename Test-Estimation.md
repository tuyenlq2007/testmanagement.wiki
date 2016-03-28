
### 13 Test Estimation

Estimation is a prediction of how much time it takes to perform an activity.

#### 13.1 The Estimation Process

1. Define the purpose of the estimation—Is this estimation the first
approach, for a proposal, or for detailed planning?

2. Plan the estimating task—Estimation is not a two-minute task; set
sufficient time aside for it.

3. Write down the basis for the estimation—Here the scope and the
size of the work are determined, and all factors that may influence
the estimates are registered. This includes factors related to the
nature of the processes we are working by, the nature of the project
we are working in, the people we are working with, and any risks
we are facing.

4. Break down the work—This is the work breakdown (i.e., the listing
of all the tasks to estimate). Do this as well as possible in relation to
the purpose.

5. Estimate—Use more than one technique as appropriate.

6. Compare with reality and reestimate—This is the ongoing monitoring
and control of how the work that we have estimated is actually going.


#### 13.2 Estimation Techniques

The following estimation techniques are the most used and an expression of
the best practice within estimation.

 FIA (finger in the air) or best guess

 Experience-based estimation

 Analogies and experts

 Delphi technique

 Three-point estimation (successive calculation)

 Model-based estimation

 Function points

 Test points

 Percentage distribution

##### 13.2.1 Estimation; Delphi Technique

 Each member of the group gives an estimate.

 The group is informed about the average and distribution of the estimates.

 Those giving estimates in the lower quartile and in the upper
quartile are asked to tell the rest of the group why their estimates
were as they were.

 The group estimates again—this time taking the previous result and
the provided arguments for the “extreme” estimates into account.

 This may continue two, three, four, or more times until the variation
in the estimates is sufficiently small.

##### 13.2.2 Estimation; Three-Point Estimation

Vo = most optimistic; Vs = most likely; Vp = most pessimistic; and Vm = mean

We can use the approximated formula to derive:

**Vm = (Vo + 3*Vs + Vp) / 5**

**S = (Vp – Vo) / 5 (the standard deviation)**

**For the 5% interval the formulas are:**

**5%: Vm – 2S 95%: Vm + 2S**

`Let us say that for a testing task we have reckoned:`

`Vo = 70 hours Vs = 80 hours Vp = 110 hours`

`We calculate:`

`Vm = (Vo + 3*Vs + Vp)/5 = (70 + 3*80 + 110)/5 = 84`

`S = (Vp – Vo)/5 = (110 – 70)/5 = 8`

`The upper value in the 95% interval = 84 + 2 * 8 = 100`

`Therefore if we want to be 95% sure that we’ll finish in time our estimate for`

`the given task should be 100 hours.`
