---
id: version-2.0.0-aut-at-scale
title: The Toolkit at Scale
original_id: aut-at-scale
---

As your collections grow, you may need to provide more resources, and adjust
Apache Spark configuration options. Apache Spark has great
[Configuration](https://spark.apache.org/docs/latest/configuration.html) and
[Tuning](https://spark.apache.org/docs/latest/tuning.html) guides that are
worth checking out. If you're not sure where to start with scaling, join us in
[Slack](http://slack.archivesunleashed.org/) in the `#aut` channel, and we
might be able to provide some guidance.

## A Note on Memory and Cores

As your datasets grow, you may need to provide more memory to Apache Spark.
You'll know this if you get an error saying that you have run out of "Java Heap
Space."

You can add a
[configuration](https://spark.apache.org/docs/latest/configuration.html) option
for adjusting available memory like so:

```shell
spark-shell --driver-memory 4G --jars /path/to/aut-2.0.0-fatjar.jar
```

In the above case, you give Apache Spark 4 GB of memory to execute the program.

In some other cases, despite giving AUT sufficient memory, you may still
encounter Java Heap Space issues. In those cases, it is worth trying to lower
the number of worker threads. When running locally (i.e., on a single laptop,
desktop, or server), by default AUT runs a number of threads equivalent to the
number of cores in your machine.

On a 16-core machine, you may want to drop to 12 cores if you are having memory
issues. This will increase stability but decrease performance a bit.

You can do so like this (the example is using 12 threads on a 16-core machine):

```shell
spark-shell --master local[12] --driver-memory 4G --jars /path/to/aut-2.0.0-fatjar.jar
```

If you continue to have errors, look at your output and logs. They will usually
point you in the right direction. For instance, you may also need to increase
the network timeout value. Once in a while, AUT might get stuck on an odd
record and take longer than normal to process it. The `--conf
spark.network.timeout=10000000` will ensure that AUT continues to work on
material, although it may take a while to process. This command then works:

```shell
spark-shell --master local[12] --driver-memory 90G --conf spark.network.timeout=10000000 --jars /path/to/aut-2.0.0-fatjar.jar
```

## Very Large Records

A single very large record (for example, a multi-gigabyte video) used to fail a
whole job with an `OutOfMemoryError`, no matter how much memory Apache Spark
had. Now, by default, the Toolkit skips any record whose payload is larger than
512 MiB and logs a warning, and the rest of the job carries on.

You can change the limit, in bytes, with the `aut.maxBinaryBytes` Java system
property. It is read on the executors, so set it for both the driver and the
executors. This example raises the limit to 1 GiB:

```shell
spark-shell --driver-memory 8G --driver-java-options "-Daut.maxBinaryBytes=1073741824" --conf spark.executor.extraJavaOptions=-Daut.maxBinaryBytes=1073741824 --jars /path/to/aut-2.0.0-fatjar.jar
```

A Java byte array can't hold much more than 2 GiB, so records larger than that
can't be read, whatever the limit is set to.

## Reading and Writing Data in S3

The Toolkit can read web archives from, and write derivatives to, Amazon S3 and
S3-compatible object stores such as Ceph, MinIO, or SeaweedFS. There are two
ways to do it:

- **`s3a://` paths**, using Hadoop's S3A connector. This is the most complete
  option: it reads and writes, works with Apache Spark's own readers and writers
  (`.write.parquet(...)`, `.write.csv(...)`), and handles every AWS region. Use
  it for Amazon S3.
- **`s3://` paths**, using the S3 client built into the Toolkit. It only reads
  web archives, but needs no extra packages, so it's a quick way to load a
  collection from an S3-compatible store.

### s3a:// paths

Hadoop's S3A connector isn't bundled with the Toolkit or with Apache Spark, so
add it with `--packages` when you start Spark. Its version must match the
version of Hadoop your Spark runs on. Spark 3.5 uses Hadoop 3.3.4:

```shell
spark-shell --jars /path/to/aut-2.0.0-fatjar.jar --packages org.apache.hadoop:hadoop-aws:3.3.4
```

If you're not sure which Hadoop version your Spark uses, run this in
`spark-shell`:

```scala
org.apache.hadoop.util.VersionInfo.getVersion
```

Then provide your AWS access key and secret key, and use `s3a://` paths. This
example finds the top ten domains in a collection stored in S3:

```scala
import io.archivesunleashed._
import io.archivesunleashed.matchbox._

sc.hadoopConfiguration.set("fs.s3a.access.key", "<my-access-key>")
sc.hadoopConfiguration.set("fs.s3a.secret.key", "<my-secret-key>")

RecordLoader.loadArchives("s3a://<my-bucket>/*.gz", sc)
  .keepValidPages()
  .map(r => ExtractDomain(r.getUrl))
  .countItems()
  .take(10)
```

Derivatives can be written straight back to S3:

```scala
RecordLoader.loadArchives("s3a://<my-bucket>/*.gz", sc)
  .webpages()
  .write
  .parquet("s3a://<my-derivatives-bucket>/parquet/webpages")
```

If you leave out the keys, S3A looks for credentials in the usual AWS places,
such as the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` environment
variables, or an EC2 instance profile.

In PySpark, start `pyspark` with the same `--packages` option, and set the keys
on the Hadoop configuration:

```python
from aut import *

hadoop_conf = sc._jsc.hadoopConfiguration()
hadoop_conf.set("fs.s3a.access.key", "<my-access-key>")
hadoop_conf.set("fs.s3a.secret.key", "<my-secret-key>")

warcs = WebArchive(sc, sqlContext, "s3a://<my-bucket>/*.gz")

warcs.webpages() \
  .write \
  .parquet("s3a://<my-derivatives-bucket>/parquet/webpages")
```

You can also set any of these options when you start Spark, instead of in the
shell. Spark passes every `spark.hadoop.` option on to the Hadoop
configuration:

```shell
spark-shell --jars /path/to/aut-2.0.0-fatjar.jar \
  --packages org.apache.hadoop:hadoop-aws:3.3.4 \
  --conf spark.hadoop.fs.s3a.access.key=<my-access-key> \
  --conf spark.hadoop.fs.s3a.secret.key=<my-secret-key>
```

The [`spark-submit` extraction jobs](aut-spark-submit-app.md#reading-from-and-writing-to-hdfs-or-s3)
take `--conf` options the same way, and can read from and write to `s3a://`
paths.

#### S3-compatible endpoints

For an S3-compatible store, also give S3A the store's endpoint, and turn on
path-style access, which most of these stores need:

```scala
sc.hadoopConfiguration.set("fs.s3a.access.key", "<my-access-key>")
sc.hadoopConfiguration.set("fs.s3a.secret.key", "<my-secret-key>")
sc.hadoopConfiguration.set("fs.s3a.endpoint", "https://<my-end-point>")
sc.hadoopConfiguration.set("fs.s3a.path.style.access", "true")

RecordLoader.loadArchives("s3a://<my-bucket>/*.gz", sc)
```

### s3:// paths

The Toolkit's built-in S3 client reads `s3://` paths. It is configured with
three environment variables, set before you start Spark:

```shell
export S3_ENDPOINT=https://<my-end-point>
export AWS_ACCESS_KEY_ID=<my-access-key>
export AWS_SECRET_ACCESS_KEY=<my-secret-key>

spark-shell --jars /path/to/aut-2.0.0-fatjar.jar
```

Then load web archives with `s3://` paths, in Scala or Python:

```scala
import io.archivesunleashed._

RecordLoader.loadArchives("s3://<my-bucket>/collection/", sc).webpages()
```

A few things to keep in mind:

- The variables only need to be set where the Spark driver runs. The Toolkit
  passes the endpoint and keys on to the executors itself.
- The client signs its requests for the `us-east-1` region. For Amazon S3
  buckets in any other region, use `s3a://` paths.
- To write derivatives, use `s3a://` paths, or a local or HDFS path. The
  built-in client is only used for loading web archives.

### Directories

Loading a directory works differently for the two kinds of paths:

- An `s3a://` directory, like a local or HDFS directory, loads only the files
  directly in it. Use a glob such as `s3a://<my-bucket>/collection/*.gz` to pick
  files, or `s3a://<my-bucket>/collection/*/*.gz` to go one level down.
- An `s3://` directory also loads every file in its subdirectories.

### Troubleshooting S3

`java.lang.ClassNotFoundException: Class org.apache.hadoop.fs.s3a.S3AFileSystem
not found` means the S3A connector isn't loaded. Start Spark with
`--packages org.apache.hadoop:hadoop-aws:3.3.4`.

A `NoSuchMethodError` or `NoClassDefFoundError` mentioning `org.apache.hadoop`
usually means the `hadoop-aws` version doesn't match your Spark's Hadoop
version. Check it with `org.apache.hadoop.util.VersionInfo.getVersion`, and use
that version in `--packages`.

`Reading s3://... needs the S3_ENDPOINT, AWS_ACCESS_KEY_ID and
AWS_SECRET_ACCESS_KEY environment variables` means you used an `s3://` path
without setting them up. Set the variables before starting Spark, or use an
`s3a://` path instead.

If a large job stalls with an error like this:

```shell
INFO AmazonHttpClient: Unable to execute HTTP request: Timeout waiting for connection from pool
org.apache.http.conn.ConnectionPoolTimeoutException: Timeout waiting for connection from pool
```

S3A has run out of connections. Raise the limit:

```scala
sc.hadoopConfiguration.setInt("fs.s3a.connection.maximum", 200)
```
