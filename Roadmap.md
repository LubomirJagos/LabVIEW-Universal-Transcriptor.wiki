This is list of things which were implemented and which will be or are waiting and also some dream functions :dagger: 

Arrays
------
+ OK = implemented as "vector<datatype>"
- NOT OK = BuildArray, Insert Into Array, ... work only for 1D array
- NOT OK = add some VI which will be able to optimalize result code and change vector<> to static allocated array which improve performance, this can happen just using regular pattern for string replace on particular diagram result C code

Cluster
-------
+ OK = creating datatype name based on cluster items datatypes, not using their names at all, because information about datatype is not passed between different diagrams, ie. on cluster output terminal from case structure can have multiple cluster connected inside which has same datatype items but different names

System VIs
----------
+ OK = implemented basic LabVIEW system VI for arithemetic, code execution (loops, case structure, ....)
