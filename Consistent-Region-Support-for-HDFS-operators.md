# HDFS2FileSink

HDFS file system has the following limitations in terms or writing files:
* Random write access not supported - this causes challenges with resetting the operator as we cannot randomly move the file pointer back to a checkpoint location.
* Append - in our experiments in supporting append with file write, this feature still seems somewhat unstable.  I was not able to get it to run without modifying file replication count.  In my opinion, we should not be in the business of changing this file setting.  But if the cluster is not set up correctly, append feature does not work.

The danger with HDFS2FileSink with consistent region is that because we cannot append to a file, if we reopen the same file for writing, we end up overwriting data that has been stored in the file.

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

* On Init:  The operator checks if the file to be opened exists.  If the file already exists, the operator move existing file to another directory or rename the file.  The operator will create the file with the name from the parameter.
* On Drain: The operator will flush all tuples stored in its internal buffer to the HDFS file system.  The operator will not close the file.  
* On Checkpoint:  The operator does not need to do anything.
* On Reset: The operator does not need to do anything

Add following parameters:
* onFileExist- parameter to control what to do if a file already exists.  Default is overwrite.
    * "overwrite" - overwrite file
    * "move" - move file to another directory as specified by "moveToDirFileExist" parameter.
* moveToDirOnFileExist: dir to move the file to, if onFileExist parameter is set to move the file to another directory:  This parameter must be set of onFileExist is set to move.

On a separate topic, we can also add the following feature for Streams 3.2.2:
* moveOnClose - boolean to control if file should be moved when it is closed.
* moveToDirOnClose - dir to move files to if moveOnClose is set to true.  This must be set if moveOnClose is enabled.

With this approach, the user will get the following behavior:
* When a consistent state is being established, the operator will flush all its internal buffer to the HDFS file system, and reduce the chance of losing that data if the HDFS2FileSink operator crashes.  
* If an upstream operator crash, the reset method is called.  When tuples are replayed, the HDFS2FileSink operator will simply write the tuples out to the same file.  As a result, duplicated tuples can be resulted in the file.
* If the HDFS2FileSink operator crashes, the operator will be restarted.  On initialize, it checks if the file exists.  In this case, the file will exist, and we will move it to a location as specified by the user. In the case of reset, we may have to append an unique identifier like pe launch count, timestamp to the file before we move it.  The concern is that if the operator crash quickly multiple times, we may end up overwriting the files that have been moved if the same name is used. We will create a new file as specified by parameter.

## Case 2:  Dynamic Filename

In the second case, the filename can be generated dynamically using a combination of these variables:
* %HOST The host that is running the processing element (PE) of this operator.
* %FILENUM The file number, which starts at 0 and counts up as a new file is created for writing.
* %PROCID The process ID of the processing element.
* %PEID The processing element ID.
* %PELAUNCHNUM The PE launch count.
* %TIME The time when the file is created. If the timeFormat parameter is not specified, the default time format is yyyyMMdd_HHmmss.

To support this case, we need to do the following:
* On Init:  The operator regenerates the filename to be used for writing.  If file exists, overwrite or move file as specified by parameter.
* On Drain: The operator will flush all tuples stored in its internal buffer to the HDFS file system.  The operator will not close the file.  
* On Checkpoint:  The operator saves the current filename to checkpoint.  It also saves the current filenum value to checkpoint.
* On Reset: The operator checks if the filename has changed.  If the filename has changed, close the current file.  It checks if the filename with checkpoint exists, if so, copy and move to another directory.  The operator creates the file with filename from checkpoint.  When the next tuple comes in, the operator opens the file and start writing.  Operator restores fileNum value from checkpoint.

With this approach, the user will get the following behavior:

* When a consistent state is being established, the operator will flush all its internal buffer to the HDFS file system, and reduce the chance of losing that data if the HDFS2FileSink operator crashes.
* If an upstream operator crash, the reset method is called. On reset, we will reopen files that are stored in the checkpoint.  If file already exist, we will move the file to a user-defined location to avoid losing data from these files.  If close modes like tuplesPerFile, bytesPerFile, timePerFile are set, these counters are reset to 0, and we will start over as we are writing the file from scratch.
* If the HDFS2FileSink operator crashes, the operator will be restarted. On initialize, it checks if the file exists. In this case, the file will exist, and we will move it to a location as specified by the user. We will create a new file as specified by parameter.
* In this case, we guaranteed that tuples will be written to a file at least once.  We do not guaranteed that the tuples will be written to the same file as if there has been no failures.

## Case 3:  Filename coming from input tuple

HDFS2FileSink operator also allows user to provide filename as an input attribute.  The current behavior is that if the filename has changed from the one we are writing to, we will close the current file, create file as specified by the input attribute.  If file already exists, the file will be overwritten.

To support this case, we need to do the following (same as case 2):
* On Init:  The operator regenerates the filename to be used for writing.  If file exists, overwrite or move file as specified by parameter.
* On Drain: The operator will flush all tuples stored in its internal buffer to the HDFS file system.  The operator will not close the file.  
* On Checkpoint:  The operator saves the current filename to checkpoint.  It also saves the current filenum value to checkpoint.
* On Reset: The operator checks if the filename has changed.  If the filename has changed, close the current file.  It checks if the filename with checkpoint exists, if so, copy and move to another directory.  The operator creates the file with filename from checkpoint.  When the next tuple comes in, the operator opens the file and start writing.  Operator restores fileNum value from checkpoint.

In addition, we need to look at this code again and support the onFileExist and moveToDirOnFileExist parameters with this feature.  We do not want to overwrite files without user's permission.