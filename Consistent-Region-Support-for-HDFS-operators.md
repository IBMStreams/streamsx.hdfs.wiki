# HDFS2FileSink

HDFS file system has the following limitations when writing files:
* Random write access not supported - this causes challenges with resetting the operator as we cannot randomly move the file pointer back to a checkpoint location.

* Append - for append to work on a very small cluster (< 3 hosts), we need to configure the file replication count to 1 for append to work properly.

    * We need to set up a bigger cluster to test if append works in default configurations.

## Goals
Due to the limitations with HDFS write, our goal for consistent region is to achieve at least once processing, where we allow for duplicated tuples to be written in the file.  We do not want to accidentally overwrite data that is already written to the file system.

## Case 1:  Static filename

At the most basic level, HDFS2FileSink only needs a file with a static filename.

```
() as lineSink1 = HDFS2FileSink(Functor_3_out0 as inPort0Alias)  
{  
    param  
        file: "consistent.txt";  
}
```

* On Init:  The operator creates the file.  The operator does not actually create the file on init.  It simply creates a handle.  The operator will open and write to file when it receives tuples on #process method.

    On initialize, the operator checks if it is restsarting in a consistent region.  If the operator is restarting, the operator discards tuples until reset is called.  On reset, the operator opens the file again in append mode and continues writing.  This ensures that data already stored in the file will not be overwritten.

* On Drain: The operator will flush all tuples stored in its internal buffer to the HDFS file system.  The operator will not close the file.  

* On Checkpoint:  The operator saves the current filename, # of tuples written to file, file size as known by the operator and fileNum.

* On Reset: The operator opens the file as saved in the checkpoint.  The file will be opened in append mode.  The operator reset the states of its HdfsFile object (internal object for storing state of the file as known to the operator).  States of file includes: filename, tupleCnt and size.  

* On ResetToInit: The operator closes the current file, and restores the operator back to its initialization state.  A new file will be opened (based on init state).  The file will be opened in overwrite mode, and existing content in the file will be overwritten.

The general idea is that files will be opened in append mode if the operator is reset.  All other files will be opened in overwrite mode.

<Removed parameters to be added as we now get append to work>

With this approach, the user will get the following behavior:
* When a consistent state is being established, the operator will flush all its internal buffer to the HDFS file system, and reduce the chance of losing that data if the HDFS2FileSink operator crashes.  
* If an upstream operator crash, the reset method is called.  When tuples are replayed, the HDFS2FileSink operator will continue writing to the file in append mode.
* If the HDFS2FileSink operator crashes, the operator will be restarted.  Tuples received between operator allPortsReady and reset will be discarded.  After the operator is reset, tuples will be written at the end of the file.

## Case 2:  Dynamic Filename

In the second case, the filename can be generated dynamically using a combination of these variables:
* %HOST The host that is running the processing element (PE) of this operator.
* %FILENUM The file number, which starts at 0 and counts up as a new file is created for writing.
* %PROCID The process ID of the processing element.
* %PEID The processing element ID.
* %PELAUNCHNUM The PE launch count.
* %TIME The time when the file is created. If the timeFormat parameter is not specified, the default time format is yyyyMMdd_HHmmss.

To support this case, we need to do the following:
* On Init:  The operator regenerates the filename to be used for writing.  The file is opened in overwrite mode.
* On Drain: The operator will flush all tuples stored in its internal buffer to the HDFS file system.  The operator will not close the file.  
* On Checkpoint:  The operator saves the current filename, tupleCount, fileSize, and fileNum to checkpoint.  
* On Reset: The operator closes the current file and opens the file from checkpoint in append mode.  When the next tuple comes in, the operator writes tuple to the file in append mode.  Operator restores fileNum value from checkpoint.

With this approach, the user will get the following behavior:

* When a consistent state is being established, the operator will flush all its internal buffer to the HDFS file system, and reduce the chance of losing that data if the HDFS2FileSink operator crashes.

* If an upstream operator crash, the reset method is called. On reset, we will reopen files that are stored in the checkpoint.  File is opened in append mode, so content will be appended to the file. If close modes like tuplesPerFile, bytesPerFile are specified, the tuple count and file size information is restored from the checkpoint.  This ensures that tuples meant to be written to the file continues to be written same file. 

    If close mode is set to timePerFile, the timer will be reset to 0.  

* If the HDFS2FileSink operator crashes, the operator will be restarted. On initialize.  On initialization, we detect if the operator is restarting in a consistent region.  Tuples between allPortsReady and reset will be discarded.  When reset is called, we open the file from checkpoint in append mode, and will start appending tuples to the file.

* When a new file is needed, a new file name will be generated as usual.  The file will be opened in overwrite mode.

* We guaranteed that tuples will be written to a file at least once.  We do not guaranteed that the tuples will be written to the same file as if there has been no failures.

## Case 3:  Filename coming from input tuple

HDFS2FileSink operator also allows user to provide filename as an input attribute.  The current behavior is that if the filename has changed from the one we are writing to, we will close the current file, create file as specified by the input attribute.  If file already exists, the file will be overwritten.

To support this case, we follow the same design for Case 2.

There is an existing request to support append mode for this case. i.e when we open a file with the filename from input attribute, open the file in append mode, so customer can write to multiple files.  This feature is not targeted for 3.2.2 at the moment even though we get append working.

# HDFS2FileSource

HDFS supports random read.  With the HDFS FileSystem API and resulting input stream API, one can determine where we are when we are reading a file.

To support consistent region with HDFS2FileSource, the operator needs to be able 