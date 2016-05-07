# An Implementation Using Decision Trees
This implementation utilises the concept of decision tree’s to learn the normal behaviour of the system. This method was chosen as an optimal machine learning technique because it is highly scalable and once the training traces have been ‘learnt’, it is very easy to compare other system traces against it.

This method is optimal in terms of resource and performance because it exists the moment the sample data fails the check of normality, and the structured nature of the decision tree reduces resource usage by consolidating initial system calls.
In order to create the decision tree, the Python data type `defaultdict`, a sub-class to `dict`, is used to map the system calls. The `defaultdict` will contain keys (system calls), and each key will contain a child or branch `defaultdict` data type; and so on, until the final system call in a sample trace becomes the leaf node. This tree model allows for easy traversal when comparing system call traces.

As the decision tree is made up of only normal system traces, the algorithm can only determine if a tested system call trace is normal or not. It cannot determine a probability that ascertains the proximity of accuracy of the decision (normal or not).

The decision tree of normal system calls would look similar to the following:

![https://raw.githubusercontent.com/sweetmanC/Intrusion-Detection-System-Proof-of-Concept/master/wiki/treemap1.png](treemap1)

Once the decision tree is created, the checking of system traces against it is very simple. The sample trace is broken down into the sequence of system calls as ordered in the file, and then the decision tree is traversed. It checks the system call against the current node, if the system call exists, it continues onto the child nodes utilising the next system calls. If at any stage it is determined that a system call does not exist at a given branch/node level, the IDS ceases the check and flags the sample trace as an attack. If the sample trace runs out of system calls before reaching a leaf node, it returns a normal value, and if reaches a leaf node before completing the sample trace it also returns as normal.

A limitation to this method is its very strict nature. If there is any variation in the sample traces compared to the training traces, they will be flagged as an attack. Another limitation to this method is that because there is no reference frame for when the training or sample traces were taken, an assumption has to be made where the sample and training traces start at the frame of reference. Otherwise this would mean that a sample trace could be normal system operation, but an outlying system call was placed in front of it, meaning that it does not following a normal system call sequence. In order to counter this, each system call within a trace could be used as the starting point; however this would exponentially increase the computational cost of the algorithm. 

A further limitation is that this algorithm does not conduct any post or pre-pruning. This loss costs the algorithm some computational performance, and if the sample sizes were significantly larger, would need to be implemented to increase performance. If attack traces were included and flagged within the decision tree (figure 2), it would enable for easier post-pruning and for the calculation of approximations in order to predict the final likelihood outcomes.

![https://raw.githubusercontent.com/sweetmanC/Intrusion-Detection-System-Proof-of-Concept/master/wiki/treemap2.png](treemap2)

This post-pruning would reduce the resource footprint of the decision tree and quicken decisions that are made when traversing the tree with sample traces.

![https://raw.githubusercontent.com/sweetmanC/Intrusion-Detection-System-Proof-of-Concept/master/wiki/treemap3.png](treemap3)

##Pseudo Code 
