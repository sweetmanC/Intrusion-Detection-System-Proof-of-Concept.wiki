# Introduction
Intrusion Detection Systems (IDS) are a second level defence to computer systems. An anomaly IDS builds a ‘normal’ profile for system operation, and anything that deviates from normal behaviour can be flagged as a potential attack. Using normal system call data and a series of pre-defined attack data, this project will develop a python implementation of an Intrusion Detection System utilising machine learning theories. Utilising two machine learning theories, Decision Trees and Cluster Analysis, this project will describe and implement both methods and include computational costs and the false alarm rate for each implementation.

An example of the system call data being utilised for training is as follows (1-2-tv762):

`setpgrp ioctl setpgrp ioctl ioctl setpgrp ioctl close close close ioctl ioctl close close close close close close execve open mmap open mmap mmap munmap mmap close open mmap mmap munmap mmap mmap close open mmap mmap munmap mmap mmap close open mmap close open mmap mmap munmap mmap close open mmap mmap munmap mmap close open mmap mmap munmap mmap close open mmap mmap munmap mmap close close munmap close close close close close close close close close close close close close close close close close open stat open open close ioctl ioctl ioctl ioctl close open pipe vfork close ioctl ioctl close lstat close unlink close close close close exit`

These system calls represent a trace of system operation, and a reference frame cannot be determined for when or where within the system operation and machine execution space the trace was taken. Utilising 400 trace of normal system execution and machine learning tools, an IDS should be able to determine with accuracy, if other traces match the normal system execution. The data provided to assist in algorithm development and analysis contains the following:

` /Attack Data – 10 attacks/`

 `/Training Data – 100 traces/`

 `/Validation Data – 400 traces/`

__Attack Data – 10 attacks.__ This folder of data contains ten sub folders, each represent an attack profile. Within each attack profile is a series of traces linked to the attack profile. However, not every trace within each attack profile is an attack trace. The IDS will be required to determine which traces are normal and which traces to raise the alarm on. This analysis only requires an alarm to be flagged if more than one trace within an attack profile does not conform to normal system operation.

__Training Data – 100 traces.__ This is the data source for the normal system operation traces. These traces represent a portion of normal system operation and the IDS are required to learn normal operating behaviour from this data. 

__Validation Data – 400 traces.__ This data cannot be used to train the IDS. This data is a set of system traces used to validate the algorithms developed during this analysis. The data itself is an extended set of normal system operating traces that are used to determine the accuracy, or False Alarm Rate (FAR) of the implemented algorithm.

#Implementation Methods
The two methods chosen to be implemented to solve these problems are decision trees and cluster analysis. These methods were chosen because of their ability to compare data sets and determine if system traces match the normal trained variables, while maintaining a low resource and computational footprint.

The decision tree implementation will build a tree of normal operating system calls, so that when the algorithm checks a new trace it simply steps through the tree to compare the order of system calls. With the use of only ‘normal’ data, it means that all leaf nodes within the decision tree end in ‘normal’, or meaning that the order of system calls is deemed as normal. Without a specific set of ‘attack’ traces to add to the decision tree (leaf nodes ending in ‘attack’), a percentage of accuracy cannot be added to the calculation of data; where a shortened order of system calls might result in a 40% chance of ending in attack, due to a branch that extends deeper than the length of sampled system calls. With this factor in consideration, it means that all checks for normal system calls will result in either a pass or fail, it is normal and exists within the decision tree, or it is an attack and doesn’t exist.

The cluster analysis implementation takes a simplified data comparison approach to the IDS. The implemented method will create the normal system call traces as cluster data within a list or two-dimensional matrix, and then create separate clusters out of the system call traces being test. The algorithm will then compare the clusters against each other and if there is no match, the cluster will not be deemed normal operating system calls. 
These methods were implemented based on perceived accuracy and proficiency, along with the ability to successfully implement the algorithms.

# An Implementation Using Decision Trees
This implementation utilises the concept of decision tree’s to learn the normal behaviour of the system. This method was chosen as an optimal machine learning technique because it is highly scalable and once the training traces have been ‘learnt’, it is very easy to compare other system traces against it.

This method is optimal in terms of resource and performance because it exists the moment the sample data fails the check of normality, and the structured nature of the decision tree reduces resource usage by consolidating initial system calls.
In order to create the decision tree, the Python data type `defaultdict`, a sub-class to `dict`, is used to map the system calls. The `defaultdict` will contain keys (system calls), and each key will contain a child or branch `defaultdict` data type; and so on, until the final system call in a sample trace becomes the leaf node. This tree model allows for easy traversal when comparing system call traces.

As the decision tree is made up of only normal system traces, the algorithm can only determine if a tested system call trace is normal or not. It cannot determine a probability that ascertains the proximity of accuracy of the decision (normal or not).

The decision tree of normal system calls would look similar to the following:

![treemap1](treemap1)

Once the decision tree is created, the checking of system traces against it is very simple. The sample trace is broken down into the sequence of system calls as ordered in the file, and then the decision tree is traversed. It checks the system call against the current node, if the system call exists, it continues onto the child nodes utilising the next system calls. If at any stage it is determined that a system call does not exist at a given branch/node level, the IDS ceases the check and flags the sample trace as an attack. If the sample trace runs out of system calls before reaching a leaf node, it returns a normal value, and if reaches a leaf node before completing the sample trace it also returns as normal.

A limitation to this method is its very strict nature. If there is any variation in the sample traces compared to the training traces, they will be flagged as an attack. Another limitation to this method is that because there is no reference frame for when the training or sample traces were taken, an assumption has to be made where the sample and training traces start at the frame of reference. Otherwise this would mean that a sample trace could be normal system operation, but an outlying system call was placed in front of it, meaning that it does not following a normal system call sequence. In order to counter this, each system call within a trace could be used as the starting point; however this would exponentially increase the computational cost of the algorithm. 

A further limitation is that this algorithm does not conduct any post or pre-pruning. This loss costs the algorithm some computational performance, and if the sample sizes were significantly larger, would need to be implemented to increase performance. If attack traces were included and flagged within the decision tree (figure 2), it would enable for easier post-pruning and for the calculation of approximations in order to predict the final likelihood outcomes.

![treemap2](treemap2)

This post-pruning would reduce the resource footprint of the decision tree and quicken decisions that are made when traversing the tree with sample traces.

![treemap3](treemap3)

##Pseudo Code 
