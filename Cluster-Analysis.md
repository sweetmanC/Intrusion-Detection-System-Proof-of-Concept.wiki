##An Implementation Using Cluster Analysis
A solution can be implemented that uses cluster analysis to build a normal system profile, and test different system traces against it. In order to do it, each system trace is calculated into a cluster; with the axis as the system call type and the count of how often it appears. This will developed a series of separate clusters of system calls that represent normal system operation. This allows any testing traces to be calculated into similar clusters and directly compared.
This implementation allows for variations in the order of system calls to take place, without it affecting the overall cluster. However, this method may not be the most optimal because the length of each system trace cannot be determined and is not consistent. Meaning that any deviation from the training clusters and the alarm will be raised. This forces the IDS to only learn the normal amount of system calls that are made within normal operation, and therefore any variation is likely to cause a false alarm.

The system traces are easily represented by clusters through the creation of two dimensional axis. Each system trace cluster is represented by the system call axis, and the count axis as seen in Figure 4. The system trace is processed with system calls being counted and represented by either a multi-dimensional array, or nested lists. The matrix that would represent the trained data would look similar to the below table, with the index and system call as the first two dimensions, and the count as the third dimension.


Table 1
|[index]|vfork|setpgrp|ioctl|close|execve|open|mmap|munmap|lstat|pipe|Stat|
|-|-|-|-|-|-|-|-|-|-|-|
|0|2|1|1|4|1|2|2|1|4|3|1|
|1|0|4|2|6|3|5|4|5|2|0|3|
|2|1|1|2|7|2|3|8|3|0|0|2|
|…|…|…|…|…|…|…|…|…|…|…|…|
|10|4|20|4|10|5|6|8|15|1|0|5|
|…|…|…|…|…|…|…|…|…|…|…|…|
|…|…|…|…|…|…|…|…|…|…|…|…|
|50|0|2|1|4|8|1|6|2|0|4|1|


![Cluster1](https://raw.githubusercontent.com/sweetmanC/Intrusion-Detection-System-Proof-of-Concept/master/wiki/cluster1.png)


The system traces that would be compared against normal behaviour would undergo the same cluster development, counting the system calls that occur. The sample cluster is then checked against the list of normal clusters, and if a direct match cannot be found, then the cluster is flagged as not normal system operation. To highlight this limitation, a normal system trace is compared to the normal system trace at Index 1 in Table 3; the difference in the new system trace is an additional munmap and ioctl system call. The resultant cluster comparison is seen in Figure 5.


![Cluster2](https://raw.githubusercontent.com/sweetmanC/Intrusion-Detection-System-Proof-of-Concept/master/wiki/cluster2.png)


This highlights that while the new trace is perfectly normal, its variation in the number of times two system calls are made cause it to be flagged as a deviation from normal operating behaviour. This will cause the implemented method to have a higher False Alarm Rate than initially expected, but does mean that the IDS is less susceptible to potential system attacks that attempt to mimic system behaviour.
In order to improve upon this implementation, the method of cluster comparison can be modified to compare the average link between clusters, which utilises the cluster centroid, in order to reduce the FAR if required.
