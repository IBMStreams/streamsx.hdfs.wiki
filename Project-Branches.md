We followed the guidelines as documented here. https://github.com/IBMStreams/administration/wiki/Toolkit-Branching-Guidelines-to-support-Streams-3.2.2-Beta

Current Branches:

* Master -- targeted for Streams 4.0.0 next available FP
* streams_3.2.1 -- targeted for Streams 3.2.1.x
* Sequencefile -- contains the `HadoopReader`, which reads text files, compressed text files, and sequence file.  The reading is done in parallel if in a parallel region.
* bluemix -- Contains the `com.ibm.streamsx.hdfs.bluemix` toolkit for reading files via the WebHdfs REST APIs.  This is particularly useful on bluemix. 
