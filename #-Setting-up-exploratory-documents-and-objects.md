# Setting up exploratory documents to more easily integrate into targets etc.
The concept for managing the environment in an exploratory document

1. Functionalize processing steps to keep the environment clean
1. Minimize the number of objects that go from input to the visualized object output 
1. Save intermediate objects when
1. > The processing step takes a long time
1. > The upstream object depends on the cluster, whereas the downstream object can fit in the repository
1. Retain save and load commands in the document for transparency