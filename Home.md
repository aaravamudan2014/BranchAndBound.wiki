Welcome to the BranchAndBound wiki!


# Problem Definition
The problem that this code solves is the KnapSack problem. The Knapsack problem is an integer programming problem. Consider a Knapsack which has weight capacity M and a defined set of items. Each item has a weight(wi) and a value (pi). Our objective is to maximize the value of the bag while maintaining the constraint of the weight. The mathematical formulation is as shown below:

[[https://github.com/aaravamudan2014/BranchAndBound/blob/master/ProblemDefinition.jpg|alt=octocat]]


# Problem Solution
The direct approach to this problem is by enumerating all the solutions in a binary tree and iterating through them until we find the optimal solution as shown below:

[[https://github.com/aaravamudan2014/BranchAndBound/blob/master/Tree.jpg|alt=octocat]]

However, this solution tree grows exponentially with the number of independent variables. Number of nodes = 2N. Clearly, it is impractical to list all nodes. 
The branch and bound algorithm solves this issue by restricting our conditions for branching on each node. Starting from an initial solution as the root node.

# Results
Here is some of the results obtained on performing time-study experiments on the HPC cluster. Here, NBins is the number of variables. x-axis is the number of processors. y-axis is the speedup. Clearly, this algorithm has a perfect set of conditions to get a significant speedup. When there are about 4 processors, it seems to be the best situation. The explanation of this is that for each node, we do not know what kind of solution its child produces. So some threads are destined to fail while some end up providing valid direction for finding our optimal solution (It is an np-hard problem)

[[https://github.com/aaravamudan2014/BranchAndBound/blob/master/SpeedupComparison.jpg |alt=octocat]]



# References
The image for the tree graph does not belong to me, if you own the image and wish to be references, let me know.


