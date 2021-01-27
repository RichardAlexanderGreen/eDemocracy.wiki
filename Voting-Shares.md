**Concept**: Elected Representatives are allocated shares. The number of shares is based on the population of the jurisdiction times the percent of vote the representative attained in the election. Drafted Representatives are allocated shares based on the population of the jurisdiction they represent since percent-of-vote is not applicable.

**Issues**:
* It is not obvious when drafted representatives would be voting in a multi-jurisdiction context. The current design assumes that drafted representatives all come from the same jurisdiction and are therefore representatives "at large".
* Because people are mobile and there may be some delay in counting births, deaths, and moves, some algorithm needs to be defined that will produce an acceptable count of the population in a jurisdiction. 
* It might be simpler to count the number of registered voters and not worry about the number of non-adults or otherwise-disqualified residents and use that number in the allocated shares calculation.