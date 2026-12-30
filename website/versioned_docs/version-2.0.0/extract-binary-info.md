---
id: version-2.0.0-extract-binary-info
title: Extract Binary Info
original_id: extract-binary-info
---

How do I extract the binary information of PDFs, audio files, video files, word
processor files, spreadsheet files, and presentation program files to a CSV
file, or into the [Apache Parquet](https://parquet.apache.org/) format
to [work with later](df-results.md)?

You can also read from and write to Amazon S3, or an S3-compatible store, by
supplying your credentials and using `s3a://` paths. Start Spark with
`--packages org.apache.hadoop:hadoop-aws:3.3.4`. See
[Reading and Writing Data in S3](aut-at-scale.md#reading-and-writing-data-in-s3)
for the details.

## Scala RDD

**Will not be implemented.**

## Scala DF

```scala
import io.archivesunleashed._
import io.archivesunleashed.udfs._

sc.setLogLevel("INFO")

// Local web archive collection.
val warcs = RecordLoader.loadArchives("/local/path/to/warcs", sc)

// Or, an S3 hosted web archive collection.
// sc.hadoopConfiguration.set("fs.s3a.access.key", "<my-access-key>")
// sc.hadoopConfiguration.set("fs.s3a.secret.key", "<my-secret-key>")
// val warcs = RecordLoader.loadArchives("s3a://<my-bucket>/*.gz", sc)

// Choose your format: CSV or Parquet.

// For CSV:
//  .write.csv("/path/to/derivatives/csv/audio")

// For Parquet:
// .write.parquet("/path/to/derivatives/parquet/pages/")

// Either can be written to S3 too:
// .write.parquet("s3a://<my-derivatives-bucket>/parquet/pages/")

// Audio Files.
warcs.audio()
  .select($"crawl_date", $"url", $"filename", $"extension", $"mime_type_web_server", $"mime_type_tika", $"md5", $"sha1")
  .write
  .option("timestampFormat", "yyyy/MM/dd HH:mm:ss ZZ")
  .format("csv")
  .option("escape", "\"")
  .option("encoding", "utf-8")
  .save("/path/to/derivatives/csv/audio")

// Images.
warcs.images()
  .select($"crawl_date", $"url", $"filename", $"extension", $"mime_type_web_server", $"mime_type_tika", $"width", $"height", $"md5", $"sha1")
  .write
  .parquet("/path/to/derivatives/parquet/image")

// PDFs.
warcs.pdfs()
  .select($"crawl_date", $"url", $"filename", $"extension", $"mime_type_web_server", $"mime_type_tika", $"md5", $"sha1")
  .write
  .option("timestampFormat", "yyyy/MM/dd HH:mm:ss ZZ")
  .format("csv")
  .option("escape", "\"")
  .option("encoding", "utf-8")
  .save("/path/to/derivatives/csv/pdf")

// Presentation Program Files.
warcs.presentationProgramFiles()
  .select($"crawl_date", $"url", $"filename", $"extension", $"mime_type_web_server", $"mime_type_tika", $"md5", $"sha1")
  .write
  .parquet("/path/to/derivatives/parquet/presentation-program")

// Spreadsheets.
warcs.spreadsheets()
  .select($"crawl_date", $"url", $"filename", $"extension", $"mime_type_web_server", $"mime_type_tika", $"md5", $"sha1")
  .write
  .option("timestampFormat", "yyyy/MM/dd HH:mm:ss ZZ")
  .format("csv")
  .option("escape", "\"")
  .option("encoding", "utf-8")
  .save("/path/to/derivatives/csv/spreadsheet")

// Videos.
warcs.videos()
  .select($"crawl_date", $"url", $"filename", $"extension", $"mime_type_web_server", $"mime_type_tika", $"md5", $"sha1")
  .write
  .option("timestampFormat", "yyyy/MM/dd HH:mm:ss ZZ")
  .format("csv")
  .option("escape", "\"")
  .option("encoding", "utf-8")
  .save("/path/to/derivatives/csv/video")

// Word Processor Files.
warcs.wordProcessorFiles()
  .select($"crawl_date", $"url", $"filename", $"extension", $"mime_type_web_server", $"mime_type_tika", $"md5", $"sha1")
  .write
  .parquet("/path/to/derivatives/parquet/word-processor")

sys.exit
```

## Python DF

```python
from aut import *

# Web archive collection (dataset).
warcs = WebArchive(sc, sqlContext, "/path/to/aut-resources-master/Sample-Data/*gz")

# Or, an S3 hosted web archive collection.
# hadoop_conf = sc._jsc.hadoopConfiguration()
# hadoop_conf.set("fs.s3a.access.key", "<my-access-key>")
# hadoop_conf.set("fs.s3a.secret.key", "<my-secret-key>")
# warcs = WebArchive(sc, sqlContext, "s3a://<my-bucket>/*.gz")

# Choose your format: CSV or Parquet.

# For CSV:
# .write.csv('/path/to/derivatives/csv/audio')
# Include header='true' if you want headers.

# For Parquet:
# .write.parquet("/path/to/derivatives/parquet/pages/")

# Either can be written to S3 too:
# .write.parquet("s3a://<my-derivatives-bucket>/parquet/pages/")

# Audio Files.
warcs.audio() \
  .select("crawl_date", "url", "filename", "extension", "mime_type_web_server", "mime_type_tika", "md5", "sha1")\
  .write \
  .option("timestampFormat", "yyyy/MM/dd HH:mm:ss ZZ") \
  .format("csv") \
  .option("escape", "\"") \
  .option("encoding", "utf-8") \
  .save('/path/to/derivatives/csv/audio')

# Images.
warcs.images()\
  .select("crawl_date", "url", "filename", "extension", "mime_type_web_server", "mime_type_tika", "width", "height", "md5", "sha1")\
  .write\
  .parquet('/path/to/derivatives/parquet/images')

# PDFs.
warcs.pdfs()\
  .select("crawl_date", "url", "filename", "extension", "mime_type_web_server", "mime_type_tika", "md5", "sha1")\
  .write\
  .parquet('/path/to/derivatives/parquet/pdfs')

# Spreadsheets.
warcs.spreadsheets()\
  .select("crawl_date", "url", "filename", "extension", "mime_type_web_server", "mime_type_tika", "md5", "sha1")\
  .write \
  .option("timestampFormat", "yyyy/MM/dd HH:mm:ss ZZ") \
  .format("csv") \
  .option("escape", "\"") \
  .option("encoding", "utf-8") \
  .save('/path/to/derivatives/csv/spreadsheets')

# Presentation Program Files.
warcs.presentation_program()\
  .select("crawl_date", "url", "filename", "extension", "mime_type_web_server", "mime_type_tika", "md5", "sha1")\
  .write\
  .parquet('/path/to/derivatives/parquet/presentation_program')

# Videos.
warcs.video()\
  .select("crawl_date", "url", "filename", "extension", "mime_type_web_server", "mime_type_tika", "md5", "sha1")\
  .write\
  .parquet('/path/to/derivatives/parquet/video')

# Word Processor Files.
warcs.word_processor()\
  .select("crawl_date", "url", "filename", "extension", "mime_type_web_server", "mime_type_tika", "md5", "sha1")\
  .write \
  .option("timestampFormat", "yyyy/MM/dd HH:mm:ss ZZ") \
  .format("csv") \
  .option("escape", "\"") \
  .option("encoding", "utf-8") \
  .save('/path/to/derivatives/csv/word_processor')
```
