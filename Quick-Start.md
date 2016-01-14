The goal of SparkCLR is to provide C# bindings for Apache Spark Core, Spark Streaming, Spark Shell, and support both Windows and popular Linux distributions. This tutorial provides a quick introduction for creating applications using SparkCLR 1.5.200 and above distributions on Windows.    

#### Prerequisites    
* Apache Spark 1.5.2 built with Scala 2.10. 
* Windows Server 2012 or above; or, 64-bit Windows 7 or above.
* 64-bit JDK 7u85 or above; or, 64-bit JDK 8u60 or above. OpenJDK for Windows can be downloaded from [http://www.azul.com/downloads/zulu/zulu-windows/](http://www.azul.com/downloads/zulu/zulu-windows/); Oracle JDK8 for Windows is available at Oracle website.

#### Download SparkCLR distribution
First, you need to download pre-built SparkCLR distributions from <https://github.com/Microsoft/SparkCLR/releases>. When you unzip a SparkCLR distribution, you will see a directory layout as follows:

````    
|-- examples
    |-- Example SparkCLR applications
|-- localmode
    |-- Scripts for running samples and examples in local mode
|-- runtime
    |-- bin
        |-- SparkCLR Nuget package binaries and its dependencies
    |-- data    
        |-- Data files used by the samples
    |-- lib
        |-- SparkCLR jar file, available at Maven Central as well
    |-- samples
        |-- SparkCLR samples
    |-- scripts
        |-- SparkCLR job submission scripts
```` 

You can run all the samples locally by invoking `localmode\RunSamples.cmd`. The script automatically downloads Apache Spark distribution and run the samples on your local machine. Note: Apache Spark distribution is a greater than 200 Mbytes download; `Runsamples.cmd` only downloads the Apache Spark distribution once.

#### Run SparkCLR app in local mode
To run SparkCLR app in local mode, Apache Spark distribution built with Scala 2.10 needs to be downloaded, and environment variables **JAVA_HOME**, **HADOOP_HOME**, and **SPARK_HOME** must be set properly. For example - 
````
    set JAVA_HOME=\path\to\OpenJDK7
    set SPARK_HOME=\path\to\spark-1.5.2-bin-hadoop2.6
    set path=%path%;\path\to\spark-1.5.2-bin-hadoop2.6\bin
    set HADOOP_HOME=\path\to\winutils (see Notes section below for more details)
````

The steps below run **Pi** example in local mode:
* Build the project in Visual Studio 2013 or above. Note that SparkCLR package referenced in `packages.config` and `Pi.csproj` will be automatically downloaded by Visual Studio (`nuget restore`) from [nuget.org](http://nuget.org);
* Invoke `sparkclr-submit.cmd` as follows:   
````  
    cd \path\to\runtime
    scripts\sparkclr-submit.cmd 
        --exe Pi.exe \path\to\Pi\bin\[debug|release] 
        spark.local.dir %temp%    
````

#### Spark Standalone Cluster
SparkCLR **runtime** needs to be copied over to the machine where you submit SparkCLR apps to a Spark Standalone Cluster. Before following the steps below to submit **Pi** example in Client or Cluster mode, environment variables **JAVA_HOME**, **HADOOP_HOME**, and **SPARK_HOME** must be set properly.
###### Client Mode
**Pi** binaries need to copied to the machine where you submit the app:
````
    cd \path\to\runtime    
    scripts\sparkclr-submit.cmd 
        --total-executor-cores 2 
        --master <spark://host:port> 
        --exe Pi.exe \path\to\Pi\bin\[debug|release]
        spark.local.dir %temp%
````
###### Cluster Mode
To submit SparkCLR app in Cluster mode, both spark-clr*.jar and app binaries need be made available in HDFS. Let's say `Pi.zip` includes all files under `Pi\bin\[debug|release]`:
````
    hdfs dfs -copyFromLocal \path\to\pi.zip hdfs://path/to/pi
    hdfs dfs -copyFromLocal \path\to\runtime\lib\spark-clr*.jar hdfs://path/to/spark-clr-jar

    cd \path\to\runtime
    scripts\sparkclr-submit.cmd 
        --total-executor-cores 2
        --deploy-mode cluster 
        --master <spark://host:port>
        --remote-sparkclr-jar hdfs://path/to/spark-clr-jar/spark-clr_2.10-1.5.200.jar
        --exe Pi.exe hdfs://path/to/pi/pi.zip
        spark.local.dir <full-path to temp directory on any spark worker>
````

#### Notes
* This [blog post](http://nishutayaltech.blogspot.in/2015/04/how-to-run-apache-spark-on-windows7-in.html) explains how to download winutils.exe and setup **HADOOP_HOME**. 