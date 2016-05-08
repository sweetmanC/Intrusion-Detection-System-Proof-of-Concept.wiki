# An Implementation Using Decision Trees
This implementation utilises the concept of decision tree’s to learn the normal behaviour of the system. This method was chosen as an optimal machine learning technique because it is highly scalable and once the training traces have been ‘learnt’, it is very easy to compare other system traces against it.

This method is optimal in terms of resource and performance because it exists the moment the sample data fails the check of normality, and the structured nature of the decision tree reduces resource usage by consolidating initial system calls.
In order to create the decision tree, the Python data type `defaultdict`, a sub-class to `dict`, is used to map the system calls. The `defaultdict` will contain keys (system calls), and each key will contain a child or branch `defaultdict` data type; and so on, until the final system call in a sample trace becomes the leaf node. This tree model allows for easy traversal when comparing system call traces.

As the decision tree is made up of only normal system traces, the algorithm can only determine if a tested system call trace is normal or not. It cannot determine a probability that ascertains the proximity of accuracy of the decision (normal or not).

The decision tree of normal system calls would look similar to the following:

![TreeMap1](https://raw.githubusercontent.com/sweetmanC/Intrusion-Detection-System-Proof-of-Concept/master/wiki/treemap1.png)

Once the decision tree is created, the checking of system traces against it is very simple. The sample trace is broken down into the sequence of system calls as ordered in the file, and then the decision tree is traversed. It checks the system call against the current node, if the system call exists, it continues onto the child nodes utilising the next system calls. If at any stage it is determined that a system call does not exist at a given branch/node level, the IDS ceases the check and flags the sample trace as an attack. If the sample trace runs out of system calls before reaching a leaf node, it returns a normal value, and if reaches a leaf node before completing the sample trace it also returns as normal.

A limitation to this method is its very strict nature. If there is any variation in the sample traces compared to the training traces, they will be flagged as an attack. Another limitation to this method is that because there is no reference frame for when the training or sample traces were taken, an assumption has to be made where the sample and training traces start at the frame of reference. Otherwise this would mean that a sample trace could be normal system operation, but an outlying system call was placed in front of it, meaning that it does not following a normal system call sequence. In order to counter this, each system call within a trace could be used as the starting point; however this would exponentially increase the computational cost of the algorithm. 

A further limitation is that this algorithm does not conduct any post or pre-pruning. This loss costs the algorithm some computational performance, and if the sample sizes were significantly larger, would need to be implemented to increase performance. If attack traces were included and flagged within the decision tree (figure 2), it would enable for easier post-pruning and for the calculation of approximations in order to predict the final likelihood outcomes.

![TreeMap2](https://raw.githubusercontent.com/sweetmanC/Intrusion-Detection-System-Proof-of-Concept/master/wiki/treemap2.png)

This post-pruning would reduce the resource footprint of the decision tree and quicken decisions that are made when traversing the tree with sample traces.

![TreeMap3](https://raw.githubusercontent.com/sweetmanC/Intrusion-Detection-System-Proof-of-Concept/master/wiki/treemap3.png)

##Pseudo Code 
```
function build tree(system calls, trunk)
    split system calls into (next system call, remaining system calls) 
    if there are no more system calls remaining
        add the final system call to the leaf node of the tree
    else
        assign ‘node’ as the next system call
        assign remaining system calls as ‘remaining’ 
        if the current node is not within the current tree level
            create a new branch on the tree at [node] using a new dict
        else
            continue to - build tree (remaining, trunk.node)


function check against decision tree (system calls, trunk)
    split system calls into (next system call, remaining system calls) 
    if there are no more system calls remaining
        return False
    else
        assign ‘node’ as the next system call
        assign remaining system calls as ‘remaining’ 
        if the current node is not within the current tree level
            return True
        else
            check against decision tree (remaining, trunk.node)


get the list of files in the training directory
training_tree = initialize a defaultdict data type
for each file in the file list
	open the file
	system calls = read in the line from the file
	build tree (system calls, training_tree)
	close the file


get the folder list of the attack directories
for each folder in the list
    get the file list from the current attack directory
    set normal and attacks counters to 0
    for each file in the file list
        open the file
        system calls = read in the line from the file
        close the file
        result = check against decision tree(system_calls, training_tree)
        if result is True
            add 1 to attack counter 
        else
            add 1 to normal counter
    if attacks are greater than 0
        print notice to screen
```

##Computational Results
In order to determine the accuracy of the Intrusion Detection System, the False Alarm Rate must be calculated. This rate highlights the percentage of misclassifications that are found within a given sample of normal traces. In order to determine this, the system must be run using the training data to train the system, then testing the validation data against it. Out of the 400 validation traces, only five were misclassified as attacks. This has produced a False Alarm Rate of 1.25%.
```
False Alarm Rate (FAR) = (Number of Misclassifications) / (Number of Tests)
FAR = 5 / 400 = 0.0125 = 1.25 %
```
With a very low false alarm rate, we can then run the algorithm against the attack profiles provided to determine the detection rate. As the algorithm detected ten attacks, out of the ten attack profiles provided, the Detection Rate is 1.
```
Detection Rate (DR) = (Number of Detected Attacks) / (Number of Attacks)
DR = 10 / 10 = 1
```
In order to further analyse the attack profiles, table 1 was gathered to provide greater insight. This table presents the number of system traces that were flagged as attacks for each attack profile. By using the False Alarm Rate, we can determine an accurate alarm sample number. Once correcting the alarm sample numbers, it highlights that sufficient alarm samples were still present in order to flag the attack profile as a true attack.

|Attack|Total Samples|Alarm Samples|Valid Samples|Alarm (%)|True Alarm (%)|True Alarm Samples|
| --- | --- | --- | --- | --- | --- | --- |
|1-1-ffb|20|3|17|15.00|13.75|2|
|1-1-format|30|2|28|6.67|5.42|1|
|2-2-ipsweep|19|3|16|15.79|14.54|2|
|2-5-ftpwrite|31|5|26|16.13|14.88|4|
|3-1-ffb|27|6|21|22.22|20.97|5|
|3-3-ftpwrite|28|4|24|14.29|13.04|3|
|3-4-warez|18|3|15|16.67|15.42|2|
|3-5-warezmaster|11|2|9|18.18|16.93|1|
|4-1-warezclient|20|2|18|10.00|8.75|1|
|4-2-spy|31|8|23|25.81|24.56|7|


The accuracy of the implemented Intrusion Detection System is an important function, however if the algorithm cannot handle scalability, does not perform to a high standard or consumes a large amount of system resources, it is not suited to this task. In order to determine the computational cost of the implemented algorithm, a number of quantitative, comparable and functional tests are carried out.

The first test is determining the local order of growth, or n<sup>a</sup>, whereby _a_ is expressed below.

a = log(t<sub>2</sub>/t<sub>1</sub>) / log(n<sub>2</sub>/n<sub>1</sub>) 

To factor the variations in average system load, the algorithm was automatically run 100 times and the average was recorded. This data shows that the algorithm presents a greater than linear growth.


 
|N (list size)|Run-Time (seconds) 100 pass average|Local order of growth  (n^_)|
| --- | --- | --- |
|100|0.118180689812|-|
|400|0.184527280331|0.321419896854988|
|800|0.506667561531|1.45720534722717|
|1600|1.72241319895|1.76531990911003|

This data also highlights that the execution time of the algorithm is highly efficient and fast, processing 400 nodes, including comparisons, within a twentieth of a second, and is highly accurate with a low false alarm rate.
The algorithm itself outputs the following results:
```
Attack vector found in 1-1-ffb at 15.0 %
Attack vector found in 1-1-format at 6.66666666667 %
Attack vector found in 2-2-ipsweep at 15.7894736842 %
Attack vector found in 2-5-ftpwrite at 16.1290322581 %
Attack vector found in 3-1-ffb at 22.2222222222 %
Attack vector found in 3-3-ftpwrite at 14.2857142857 %
Attack vector found in 3-4-warez at 16.6666666667 %
Attack vector found in 3-5-warezmaster at 18.1818181818 %
Attack vector found in 4-1-warezclient at 10.0 %
Attack vector found in 4-2-spy at 25.8064516129 %
```
Additional profiling can determine the performance of the algorithm, including the use of the `cProfile` built-in profiler within Python. The results of profiling are as follows:
```
         74488 function calls (50271 primitive calls) in 1.134 seconds

   Ordered by: standard name

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
        1    0.002    0.002    1.134    1.134 <string>:1(<module>)
       12    0.001    0.000    0.003    0.000 dircache.py:21(listdir)
10481/100    0.316    0.000    0.460    0.005 method1_final.py:19(buildTree)
14071/235    0.415    0.000    0.615    0.003 method1_final.py:29(checkTree)
        1    0.023    0.023    1.132    1.132 method1_final.py:40(foo)
    24562    0.144    0.000    0.144    0.000 {len}
      100    0.001    0.000    0.001    0.000 {method 'append' of 'list' objects}
        1    0.000    0.000    0.000    0.000 {method 'disable' of '_lsprof.Profiler' objects}
      335    0.017    0.000    0.017    0.000 {method 'readline' of 'file' objects}
       12    0.000    0.000    0.000    0.000 {method 'sort' of 'list' objects}
    24552    0.200    0.000    0.200    0.000 {method 'split' of 'str' objects}
      335    0.015    0.000    0.015    0.000 {open}
       12    0.001    0.000    0.001    0.000 {posix.listdir}
       12    0.000    0.000    0.000    0.000 {posix.stat}
        1    0.000    0.000    0.000    0.000 {time.time}
```
This output highlights that the majority of execution time is spent calculating the length of objects and splitting strings into lists.  There are no obvious bottlenecks within the profile.
Furthermore, by importing the `resource` class, the memory usage of the script can be determined at any time. Twice within the algorithm the memory usage was recorded, once after the generation of the training decision tree and after the completion of the script. The memory usage is low and is as follows:

```
After Decision Tree Generation – 8704 KB
After Testing Attack Traces – 9176 KB
```