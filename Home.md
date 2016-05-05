# Welcome to the eph wiki!

## Why this?
1. Email box has limited storage
2. In technical field we have lot of alert related emails coming your way
3. There was need for analysing these emails and could not find simple solution

## How to?
1. Configure email address settings (username, password, folder) in java file
2. Compile it to build jar file
3. Configure flume.conf file
4. Run the flume agent to load all emails to HDFS
5. Configure email.pig file to look at source files on HDFS and output folder
6. This generates summary file on HDFS
7. Manually copy the output files from HDFS to local system 
(hadoop fs -copyToLocal <source_files_on_hdfs> <to_local_fs>)
8. Run eph.R and it will generate nice graphs