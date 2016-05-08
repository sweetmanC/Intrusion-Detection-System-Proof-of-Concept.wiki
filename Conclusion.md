#Conclusion
Machine learning is a very important factor in the design of an Intrusion Detection System, and so is the ability to develop a reliable method of determining, with some variation, normal operation behaviour.

Of the two machine learning techniques that were implemented, decision trees and cluster analysis, it was proven that the decision tree implementation was far more accurate than the cluster implementation. The implementation of decision trees proved more reliable with a 1.25% rate of misclassification, in comparison to 18.5%. 

The clustering implementation was also far more efficient in terms of computational cost, with a local order of growth of 0.5 in comparison to 1; and the execution time for the decision tree algorithm steadily grew to nearly 2 seconds, where the clustering method remained within the 1 second time frame.

These two algorithms demonstrate the trade-off between performance and accuracy in the implementation of a decision support system. While the clustering implementation is far superior in performance, its False Alarm Rate is significantly higher – reducing its overall reliability due to its inaccuracies.

With its good performance, lower memory usage and significantly smaller False Alarm Rate, the decision tree implementation is the better machine learning tool for this application.
