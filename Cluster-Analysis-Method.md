##An Implementation Using Cluster Analysis
A solution can be implemented that uses cluster analysis to build a normal system profile, and test different system traces against it. In order to do it, each system trace is calculated into a cluster; with the axis as the system call type and the count of how often it appears. This will developed a series of separate clusters of system calls that represent normal system operation. This allows any testing traces to be calculated into similar clusters and directly compared.
This implementation allows for variations in the order of system calls to take place, without it affecting the overall cluster. However, this method may not be the most optimal because the length of each system trace cannot be determined and is not consistent. Meaning that any deviation from the training clusters and the alarm will be raised. This forces the IDS to only learn the normal amount of system calls that are made within normal operation, and therefore any variation is likely to cause a false alarm.

The system traces are easily represented by clusters through the creation of two dimensional axis. Each system trace cluster is represented by the system call axis, and the count axis as seen in Figure 4. The system trace is processed with system calls being counted and represented by either a multi-dimensional array, or nested lists. The matrix that would represent the trained data would look similar to the below table, with the index and system call as the first two dimensions, and the count as the third dimension.


| index | vfork | setpgrp | ioctl | close | execve | open | mmap | munmap | lstat | pipe | Stat |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 2 | 1 | 1 | 4 | 1 | 2 | 2 | 1 | 4 | 3 | 1 |
| 1 | 0 | 4 | 2 | 6 | 3 | 5 | 4 | 5 | 2 | 0 | 3 |
| 2 | 1 | 1 | 2 | 7 | 2 | 3 | 8 | 3 | 0 | 0 | 2 |
| … | … | … | … | … | … | … | … | … | … | … | … |
| 10 | 4 | 20 | 4 | 10 | 5 | 6 | 8 | 15 | 1 | 0 | 5 |
| … | … | … | … | … | … | … | … | … | … | … | … |
| … | … | … | … | … | … | … | … | … | … | … | … |
| 50 | 0 | 2 | 1 | 4 | 8 | 1 | 6 | 2 | 0 | 4 | 1 |


![Cluster1](https://raw.githubusercontent.com/sweetmanC/Intrusion-Detection-System-Proof-of-Concept/master/wiki/cluster1.png)


The system traces that would be compared against normal behaviour would undergo the same cluster development, counting the system calls that occur. The sample cluster is then checked against the list of normal clusters, and if a direct match cannot be found, then the cluster is flagged as not normal system operation. To highlight this limitation, a normal system trace is compared to the normal system trace at Index 1 in Table 3; the difference in the new system trace is an additional munmap and ioctl system call. The resultant cluster comparison is seen in Figure 5.


![Cluster2](https://raw.githubusercontent.com/sweetmanC/Intrusion-Detection-System-Proof-of-Concept/master/wiki/cluster2.png)


This highlights that while the new trace is perfectly normal, its variation in the number of times two system calls are made cause it to be flagged as a deviation from normal operating behaviour. This will cause the implemented method to have a higher False Alarm Rate than initially expected, but does mean that the IDS is less susceptible to potential system attacks that attempt to mimic system behaviour.
In order to improve upon this implementation, the method of cluster comparison can be modified to compare the average link between clusters, which utilises the cluster centroid, in order to reduce the FAR if required.


##Pseudo Code
```
Initialise the training_data list
Get a list of all files in training sample directory
For each file in the list
	Open the file
	Read in the file and split it into an array of system calls
	Get the distinct list of system calls
	For each system call in the distinct list
		Count the number of times it occurs
		Add the system call and its count to a temporary list
	Append the temporary list to the training_data list
	Close the file

Get the list of all folders in the attack sample directory
For each folder in the list
	Initialise the validation list
	Get the list of all sample files in the current attack folder
	For each file in the list
Open the file
		Read in the file and split it into an array of system calls
		Get the distinct list of system calls
		For each system call in the distinct list
			Count the number of times it occurs
			Add the system call and its count to a temporary list
		Append the temporary list to the validation list
		Close the file
	Initialise the valid and attack counts
	For each item in the validation list
		If the item exists within the training list
			Valid data increments by 1
		Else
			Attack data increments by 1
	If more than 0 attacks occurred
		Print notice to screen
```


##Computational Results
In order to determine the accuracy of the Intrusion Detection System, the False Alarm Rate must be calculated. This rate highlights the percentage of misclassification's that are found within a given sample of normal traces. In order to determine this, the system must be run using the training data to train the system, then testing the validation data against it. Out of the 400 validation traces, 74 were misclassified as attacks. This has produced a False Alarm Rate of 18.5%. This highlights that’s the analysis that the implemented method is stricter on the number of system calls being made, and its susceptibility to misclassification.

```
False Alarm Rate (FAR) = (Number of Misclassifications) / (Number of Tests)
FAR = 74 / 400 = 0.185 = 18.5 % 
```

With a false alarm rate of 1/5th, we can then run the algorithm against the attack profiles provided to determine the detection rate; with a raised FAR, the IDS is more likely to raise the alarm on the attack profiles. As the algorithm detected ten attacks, out of the ten attack profiles provided, the Detection Rate is 1.

```
Detection Rate (DR) = (Number of Detected Attacks) / (Number of Attacks)
DR = 10 / 10 = 1
```

Because there is a FAR of almost 1/5th, we must ensure that the alarm rate for each attack in this instance is above the FAR. This alleviates any doubt over whether or not the attack is a false alarm. The below table is a breakdown of the number of alarms per attack, and the percentage of alarm classifications per attack.


| Attack |Total Samples|Alarm Samples|Valid Samples|Alarm (%)|True Alarm (%)|True Alarm Samples|
| --- | --- | --- | --- | --- | --- | --- | 
|1-1-ffb|20|16|4|80|61.5|12|
|1-1-format|30|27|3|90|71.5|21|
|2-2-ipsweep|19|7|12|36.84|18.34|3|
|2-5-ftpwrite|31|21|9|67.74|49.24|15|
|3-1-ffb|27|17|10|62.96|44.46|12|
|3-3-ftpwrite|28|18|9|64.28|45.78|12|
|3-4-warez|18|9|9|50|31.5|5|
|3-5-warezmaster|11|7|4|63.63|45.13|4|
|4-1-warezclient|20|16|4|80|61.5|12|
|4-2-spy|31|23|7|74.19|55.69|17|

From this table, with the corrected alarm samples, proves that the IDS correctly detected the attack profiles. In order to determine the computational cost of the implemented algorithm, a number of quantitative, comparable and functional tests are carried out. As this algorithm does a large number of comparisons, it is not as efficient as expected, and it's more resource intensive.

The first test is determining the local order of growth, or n<sup>a</sup>, whereby a is expressed below.

a = log⁡(t<sub>2</sub>/t<sub>1</sub>) / log⁡(n<sub>2</sub>/n<sub>1</sub>) 

To factor the variations in average system load, the algorithm was automatically run 100 times and the average was recorded. The below data highlights that the computing cost is linear, with a doubling in list size represents a doubling in the execution time. The local order of growth remains at an average of 0.5.

|N (list size)|Run-Time (seconds) 100 pass average|Local order of growth (n^_)|
| --- | --- | --- |
|100|0.055049815177917|-|
|400|0.132618184089660|0.535548566129195|
|800|0.228123981952667|0.655662091047582|
|1600|0.424444167613983|0.525393528814829|


The above table highlights that this algorithm is far more efficient at the 100 training sample trace, and its efficiency remains linear with list growth. Additional profiling can determine the performance of the algorithm, including the use of the `cProfile` built-in profiler within Python. The results of profiling are as follows:

```
         41836 function calls in 0.974 seconds

   Ordered by: standard name

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
        1    0.003    0.003    0.974    0.974 <string>:1(<module>)
       12    0.001    0.000    0.007    0.001 dircache.py:21(listdir)
        2    0.000    0.000    0.000    0.000 inspect.py:142(isfunction)
        2    0.000    0.000    0.000    0.000 inspect.py:181(istraceback)
        2    0.000    0.000    0.000    0.000 inspect.py:191(isframe)
        2    0.000    0.000    0.000    0.000 inspect.py:209(iscode)
        2    0.000    0.000    0.001    0.000 inspect.py:398(getfile)
        2    0.000    0.000    0.000    0.000 inspect.py:51(ismodule)
        2    0.000    0.000    0.000    0.000 inspect.py:59(isclass)
        2    0.000    0.000    0.000    0.000 inspect.py:67(ismethod)
        1    0.405    0.405    0.972    0.972 method2_test.py:9(foo)
        2    0.000    0.000    0.000    0.000 posixpath.py:118(dirname)
        2    0.000    0.000    0.000    0.000 posixpath.py:312(normpath)
        2    0.000    0.000    0.001    0.000 posixpath.py:341(abspath)
        2    0.000    0.000    0.000    0.000 posixpath.py:51(isabs)
        2    0.000    0.000    0.000    0.000 posixpath.py:60(join)
       18    0.000    0.000    0.000    0.000 {isinstance}
       12    0.000    0.000    0.000    0.000 {len}
    18906    0.111    0.000    0.111    0.000 {method 'append' of 'list' objects}
    17059    0.247    0.000    0.247    0.000 {method 'count' of 'list' objects}
        1    0.000    0.000    0.000    0.000 {method 'disable' of '_lsprof.Profiler' objects}
        2    0.000    0.000    0.000    0.000 {method 'endswith' of 'str' objects}
      235    0.032    0.000    0.032    0.000 {method 'index' of 'list' objects}
        2    0.000    0.000    0.000    0.000 {method 'join' of 'str' objects}
     1835    0.060    0.000    0.060    0.000 {method 'readline' of 'file' objects}
        2    0.000    0.000    0.000    0.000 {method 'rfind' of 'str' objects}
        2    0.000    0.000    0.000    0.000 {method 'rstrip' of 'str' objects}
       12    0.002    0.000    0.002    0.000 {method 'sort' of 'list' objects}
     1837    0.060    0.000    0.060    0.000 {method 'split' of 'str' objects}
        8    0.000    0.000    0.000    0.000 {method 'startswith' of 'str' objects}
     1835    0.048    0.000    0.048    0.000 {open}
        2    0.000    0.000    0.000    0.000 {posix.getcwd}
       12    0.003    0.000    0.003    0.000 {posix.listdir}
       12    0.001    0.000    0.001    0.000 {posix.stat}
        2    0.000    0.000    0.000    0.000 {sys._getframe}
        2    0.000    0.000    0.000    0.000 {time.time}
```

This profiling highlights that the algorithm itself is very efficient with the biggest consumer of execution time as the counting of system calls. 
The algorithm output is as follows:

```
Attack vector found in 1-1-ffb at 80.0 %
Attack vector found in 1-1-format at 90.0 %
Attack vector found in 2-2-ipsweep at 36.8421052632 %
Attack vector found in 2-5-ftpwrite at 67.7419354839 %
Attack vector found in 3-1-ffb at 62.962962963 %
Attack vector found in 3-3-ftpwrite at 64.2857142857 %
Attack vector found in 3-4-warez at 50.0 %
Attack vector found in 3-5-warezmaster at 63.6363636364 %
Attack vector found in 4-1-warezclient at 80.0 %
Attack vector found in 4-2-spy at 74.1935483871 %
```

Furthermore, by importing the resource class, the memory usage of the script can be determined at any time. Twice within the algorithm the memory usage was recorded, once after the generation of the training clusters and after the completion of the script. The memory usage is average and is as follows:
```
	After Decision Tree Generation – 12568 KB
	After Testing Attack Traces – 12568 KB
```
Note: When the original algorithm for method two was implemented, the duplicate system calls were individually removed from the list, which significantly burdened execution time. With 1600 list items, the average execution time was 29 seconds. Through the use of `cProfile`, the algorithm was adjusted with a significant performance increase.

