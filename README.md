# API Failure Analysis Using Hadoop MapReduce

A distributed log analysis system built on Hadoop MapReduce that processes large-scale API failure data to identify patterns across HTTP methods and root causes.

---

## Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Technologies](#technologies)
- [Environment Setup](#environment-setup)
- [Project Structure](#project-structure)
- [MapReduce Implementation](#mapreduce-implementation)
- [Running the Job](#running-the-job)
- [Results](#results)

---

## Overview

Modern applications depend heavily on APIs. When failures occur at scale, diagnosing patterns manually becomes impractical. This project uses the Hadoop MapReduce framework to process over 220,000 real-world API log records and aggregate failure counts by HTTP method and root cause.

The output enables engineering teams to pinpoint the most common failure combinations in their API infrastructure and prioritize remediation efforts accordingly.

**Example output:**

```
GET    | DatabaseTimeout        120
POST   | NullPointerException    55
PUT    | AuthenticationFailure   22
```

---

## Dataset

**Name:** AFID — API Failure Incident Dataset

| Property | Value |
|---|---|
| Records | ~220,000 rows |
| File size | ~43 MB |
| Format | CSV |
| Data type | Real-world API operational logs |

**Schema:**

| Column | Description |
|---|---|
| `timestamp` | Time of the API call |
| `api_name` | Name of the API |
| `service_owner` | Team or service responsible |
| `environment` | Deployment environment (e.g., prod, staging) |
| `http_method` | HTTP verb (GET, POST, PUT, etc.) |
| `endpoint` | API endpoint path |
| `status_code` | HTTP response status code |
| `error_type` | Category of the error |
| `root_cause` | Underlying cause of the failure |
| `latency` | Request latency in milliseconds |

---

## Technologies

- **Hadoop 3.3.6** — Distributed processing framework
- **Java** — MapReduce job implementation
- **HDFS** — Distributed file system for input/output
- **YARN** — Cluster resource management
- **Ubuntu Linux** — Host operating system

---

## Environment Setup

### 1. Install Java

```bash
sudo apt update && sudo apt upgrade
sudo apt install openjdk-8-jdk -y
java -version
```

Add to `~/.bashrc`:

```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export PATH=$PATH:$JAVA_HOME/bin
```

```bash
source ~/.bashrc
```

### 2. Install Hadoop

Download from the [Apache Hadoop releases page](https://dlcdn.apache.org/hadoop/common/hadoop-3.3.6/hadoop-3.3.6.tar.gz), then:

```bash
sudo mv hadoop-3.3.6 /usr/local/hadoop
sudo chown -R $USER:$USER /usr/local/hadoop
```

Add to `~/.bashrc`:

```bash
export HADOOP_HOME=/usr/local/hadoop
export HADOOP_INSTALL=$HADOOP_HOME
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin
```

```bash
source ~/.bashrc
```

### 3. Configure Hadoop (Pseudo-Distributed Mode)

Edit the following files in `/usr/local/hadoop/etc/hadoop/`:

- `hadoop-env.sh`
- `core-site.xml`
- `hdfs-site.xml`
- `mapred-site.xml`
- `yarn-site.xml`

### 4. Format HDFS and Start Services

```bash
hdfs namenode -format
start-dfs.sh
start-yarn.sh
```

Verify running processes with `jps`. Expected output:

```
NameNode
DataNode
SecondaryNameNode
ResourceManager
NodeManager
```

---

## Project Structure

```
api_project/
├── ApiFailureAnalysis.java   # MapReduce job (Mapper + Reducer + Driver)
├── ApiAnalysis.jar           # Compiled JAR
├── build/                    # Compiled .class files
└── afid.csv                  # Dataset (rename before uploading to HDFS)
```

---

## MapReduce Implementation

### Mapper

Reads each CSV record and emits a composite key consisting of the HTTP method and root cause, paired with a count of 1.

```
Input:  CSV log record
Output: (GET | DatabaseTimeout, 1)
```

### Reducer

Aggregates all values for each unique key and outputs the total failure count.

```
Input:  (GET | DatabaseTimeout, [1, 1, 1, ...])
Output: GET | DatabaseTimeout  120
```

---

## Running the Job

### Step 1 — Rename and upload the dataset

> **Note:** Rename the dataset file to `afid.csv` before uploading.

```bash
hdfs dfs -mkdir /input
hdfs dfs -put afid.csv /input
hdfs dfs -ls /input
```

### Step 2 — Compile the Java source

```bash
javac -classpath $(hadoop classpath) -d build/ ApiFailureAnalysis.java
jar -cvf ApiAnalysis.jar -C build/ .
```

### Step 3 — Submit the MapReduce job

```bash
hadoop jar ApiAnalysis.jar ApiFailureAnalysis /input/afid.csv /output_api
```

### Step 4 — View results

```bash
hdfs dfs -cat /output_api/part-r-00000
```

---

## Results

The job produces an aggregated breakdown of failure counts grouped by HTTP method and root cause. Sample output:

```
GET    | DatabaseTimeout        210
POST   | DatabaseError           98
PUT    | AuthenticationFailure   34
```

These results surface insights such as:

- Which HTTP methods generate the highest volume of failures
- Which root causes are most prevalent across the system
- Which API operations present the greatest reliability risk

Engineering teams can use this output to guide targeted improvements to the most failure-prone areas of the API infrastructure.

---

## License

This project is for academic and research purposes. The AFID dataset contains real-world operational log data and should be handled accordingly.
