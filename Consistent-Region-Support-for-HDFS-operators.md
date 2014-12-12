# HDFS2FileSink

HDFS file system has the following limitations in terms or writing files:
* Random write access not supported - this causes challenges with resetting the operator as we cannot randomly move the file pointer back to a checkpoint location.
* Append - in our experiments in supporting append with file write, this feature still seems somewhat unstable.  I was not able to get it to run without modifying file replication count.  In my opinion, we should not be in the business of changing this file setting.  But if the cluster is not set up correctly, append feature does not work.

## Goals
Due to the limitations with HDFS write, our goal for consistent region is to achieve at least once processing, where we allow for duplicated tuples to be written in the file.  

## Case 1:  Static filename

At the most basic level, HDFS2FileSink only needs a file with a static filename.

`() as lineSink1 = HDFS2FileSink(Functor_3_out0 as inPort0Alias)`

`{`

    `param`


        `file : "consistent.txt" ;`

 `}`

On Init:  The operator checks if the file to be opened exists.  If the file already exists, the operator will overwrite the file.

On Drain: The operator will flush all tuples stored in its internal buffer to the HDFS file system.  The operator will not close the file.  

On Checkpoint:  The operator does not need to do anything.

On Reset: The operator does not need to do anything

With this approach, the user will get the following behavior:
If an o