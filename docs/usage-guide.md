# Cobrix Usage Guide

Cobrix is a COBOL/EBCDIC binary file data source for Apache Spark. It parses COBOL copybooks and uses them as schemas to read mainframe files into Spark DataFrames.

## Table of Contents

- [Requirements](#requirements)
- [Adding Cobrix to your project](#adding-cobrix-to-your-project)
- [Quick Start](#quick-start)
- [Reading Files](#reading-files)
  - [Fixed-length records](#fixed-length-records)
  - [Variable-length records (RDW)](#variable-length-records-rdw)
  - [Variable blocked records (BDW + RDW)](#variable-blocked-records-bdw--rdw)
  - [ASCII text files](#ascii-text-files)
  - [Multiple input paths](#multiple-input-paths)
- [Streaming](#streaming)
- [Schema Extraction](#schema-extraction)
- [Segment Handling](#segment-handling)
  - [Filtering by segment](#filtering-by-segment)
  - [Automatic hierarchical reconstruction](#automatic-hierarchical-reconstruction)
  - [Manual hierarchical reconstruction](#manual-hierarchical-reconstruction)
- [Working without Spark](#working-without-spark)
  - [Parsing a copybook](#parsing-a-copybook)
  - [Converting RDDs](#converting-rdds)
  - [EBCDIC Processor](#ebcdic-processor)
- [Writing EBCDIC files](#writing-ebcdic-files)
- [Building an Uber Jar](#building-an-uber-jar)

---

## Requirements

| spark-cobol version | Spark version |
|---------------------|---------------|
| 0.x, 1.x            | 2.2+          |
| 2.0 – 2.5           | 2.4.3+        |
| 2.6+                | 3.2.0+        |

Java 21 is required to build and run Cobrix.

---

## Adding Cobrix to your project

**Maven (Scala 2.12):**
```xml
<dependency>
  <groupId>za.co.absa.cobrix</groupId>
  <artifactId>spark-cobol_2.12</artifactId>
  <version>2.10.3-SNAPSHOT</version>
</dependency>
```

**SBT:**
```scala
libraryDependencies += "za.co.absa.cobrix" %% "spark-cobol" % "2.10.3-SNAPSHOT"
```

**Spark shell (downloads automatically):**
```bash
spark-shell --packages za.co.absa.cobrix:spark-cobol_2.12:2.10.2
```

---

## Quick Start

```scala
val spark = SparkSession.builder().appName("Cobrix Example").getOrCreate()

val df = spark.read
  .format("cobol")
  .option("copybook", "data/my_copybook.cob")  // path to copybook file
  .load("data/my_data_files/")                 // path to data directory

df.show()
```

The `cobol` short name resolves to `za.co.absa.cobrix.spark.cobol.source`. If Spark cannot find it by short name, use the full class path:

```scala
.format("za.co.absa.cobrix.spark.cobol.source")
```

### Providing a copybook inline

Instead of a file path you can embed the copybook contents directly:

```scala
val copybook = """
  01  RECORD.
    05  ID        PIC 9(4) COMP.
    05  NAME      PIC X(30).
"""

val df = spark.read
  .format("cobol")
  .option("copybook_contents", copybook)
  .load("data/my_data_files/")
```

### Loading a copybook from the application JAR

```scala
.option("copybook", "jar:///copybooks/my_copybook.cob")
```

---

## Reading Files

### Fixed-length records

Fixed-length is the default format. The record size is derived from the copybook. You can override it:

```scala
spark.read
  .format("cobol")
  .option("copybook", "path/to/copybook.cob")
  .option("record_format", "F")
  .option("record_length", "250")   // optional — overrides copybook-derived size
  .load("path/to/data")
```

**Fixed block format (FB):**

```scala
// BDW headers present, no RDW headers, fixed records
spark.read
  .format("cobol")
  .option("record_format", "FB")
  .option("record_length", "250")
  .option("block_length", "500")    // or .option("records_per_block", "2")
  .load("path/to/data")
```

### Variable-length records (RDW)

Files transferred from mainframe often contain 4-byte Record Descriptor Word (RDW) headers prepended to each record.

```scala
spark.read
  .format("cobol")
  .option("copybook", "path/to/copybook.cob")
  .option("record_format", "V")
  .option("is_rdw_big_endian", "true")  // default: false (little-endian)
  .load("path/to/data")
```

To determine endianness, inspect the first 4 bytes of the file:
- First 2 bytes are `00 00` → little-endian
- First 2 bytes are non-zero → big-endian

If the RDW value differs from the actual record length by a fixed offset, use `rdw_adjustment`:

```scala
.option("rdw_adjustment", "-4")
```

**Using a record length field instead of RDW:**

```scala
.option("record_format", "F")
.option("record_length_field", "RECORD_LEN")
// Arithmetic expressions are supported:
.option("record_length_field", "RECORD_LEN + 10")
```

### Variable blocked records (BDW + RDW)

```scala
spark.read
  .format("cobol")
  .option("record_format", "VB")
  .option("is_bdw_big_endian", "true")
  .option("is_rdw_big_endian", "true")
  .load("path/to/data")
```

### ASCII text files

Records are split on line endings. UTF-8 is used by default.

```scala
spark.read
  .format("cobol")
  .option("copybook_contents", copybook)
  .option("record_format", "D")
  .option("ascii_charset", "ISO-8859-1")   // optional, default UTF-8
  .load("path/to/textfile.txt")
```

For better handling of special characters and partial records use format `D2`:

```scala
.option("record_format", "D2")
```

### Multiple input paths

```scala
spark.read
  .format("cobol")
  .option("copybook_contents", copybook)
  .option("paths", "/path/one,/path/two,/path/three")
  .load()
```

---

## Streaming

```scala
val spark = SparkSession.builder()
  .config("copybook", "path/to/copybook.cob")
  .config("path", "path/to/source/directory")
  .getOrCreate()

val streamingContext = new StreamingContext(spark.sparkContext, Seconds(3))

import za.co.absa.spark.cobol.source.streaming.CobolStreamer._

val stream = streamingContext.cobolStream()
stream.filter(row => row.getAs[Integer]("AMOUNT") > 0).print(10)

streamingContext.start()
streamingContext.awaitTermination()
```

---

## Schema Extraction

Extract the Spark schema without loading data:

```scala
import za.co.absa.cobrix.spark.cobol.schema.CobolSchema

val options = Map("schema_retention_policy" -> "keep_original")
val cobolSchema = CobolSchema.fromSparkOptions(Seq(copybook), options)
val sparkSchema = cobolSchema.getSparkSchema

println(sparkSchema)
```

Extract using the parser directly:

```scala
import za.co.absa.cobrix.cobol.parser.CopybookParser
import za.co.absa.cobrix.cobol.reader.policies.SchemaRetentionPolicy
import za.co.absa.cobrix.spark.cobol.schema.CobolSchema

val parsed = CopybookParser.parseSimple(copybookContents)
val schema = new CobolSchema(parsed, SchemaRetentionPolicy.CollapseRoot, inputFileNameField = "", generateRecordId = false)
println(schema.getSparkSchema)
```

Print the copybook layout:

```scala
val copyBook = CopybookParser.parseSimple(copybookContents)
println(copyBook.generateRecordLayoutPositions())
```

### Schema metadata

Cobrix attaches metadata to Spark schema fields:

| Metadata key  | Description                              |
|---------------|------------------------------------------|
| `maxLength`   | Maximum length of a string field         |
| `minElements` | Minimum number of elements in an array   |
| `maxElements` | Maximum number of elements in an array   |

```scala
// Get the maxLength of the first field
df.schema.fields(0).metadata.getLong("maxLength")
```

### Schema collapsing

When a copybook has a single root GROUP, Cobrix collapses it by default:

```scala
.option("schema_retention_policy", "collapse_root")  // default — removes the root GROUP wrapper
.option("schema_retention_policy", "keep_original")  // retains the root GROUP as a struct field
```

---

## Segment Handling

Multisegment files contain multiple record types in a single file, distinguished by a segment ID field.

### Filtering by segment

```scala
spark.read
  .format("cobol")
  .option("copybook", "path/to/copybook.cob")
  .option("record_format", "V")
  .option("segment_field", "SEG-ID")
  .option("segment_filter", "1122334")          // single segment
  // .option("segment_filter", "1122334,5566778") // multiple segments
  .load("path/to/data")
```

### Automatic hierarchical reconstruction

Cobrix can reconstruct parent-child record hierarchies automatically:

```scala
spark.read
  .format("cobol")
  .option("copybook", "path/to/copybook.cob")
  .option("record_format", "V")
  .option("segment_field", "SEGMENT_ID")
  .option("redefine_segment_id_map:0", "STATIC-DETAILS => C")
  .option("redefine_segment_id_map:1", "CONTACTS => P")
  .option("segment-children:0", "STATIC-DETAILS => CONTACTS")
  .load("path/to/data")
```

Child segments become nested arrays within parent records.

### Manual hierarchical reconstruction

Load the full multi-segment file, then split and join:

```scala
import spark.implicits._

val df = spark.read.format("cobol")
  .option("copybook", "path/to/copybook.cob")
  .option("record_format", "V")
  .load("path/to/data")

// Root segment
val dfCompanies = df.filter($"SEGMENT_ID" === "C")
  .select($"COMPANY_ID", $"STATIC_DETAILS.COMPANY_NAME", $"STATIC_DETAILS.ADDRESS")

// Child segment
val dfContacts = df.filter($"SEGMENT_ID" === "P")
  .select($"COMPANY_ID", $"CONTACTS.CONTACT_PERSON", $"CONTACTS.PHONE_NUMBER")

// Join
val dfFull = dfCompanies.join(dfContacts, Seq("COMPANY_ID"))
```

---

## Working without Spark

### Parsing a copybook

The `cobol-parser` module has no Spark dependency and can be used standalone:

```scala
import za.co.absa.cobrix.cobol.parser.CopybookParser

val parsed = CopybookParser.parseSimple(copybookContents)
println(parsed.generateRecordLayoutPositions())
```

### Converting RDDs

Convert `RDD[Array[Byte]]` or `RDD[String]` to a DataFrame using a copybook:

```scala
import za.co.absa.cobrix.spark.cobol.Cobrix

// From binary RDD
val df = Cobrix.fromRdd
  .copybookContents(copybook)
  .option("encoding", "ebcdic")
  .load(rdd)   // rdd: RDD[Array[Byte]]

// From text RDD
val df = Cobrix.fromRdd
  .copybookContents(copybook)
  .loadText(rdd)   // rdd: RDD[String]
```

### EBCDIC Processor

Process EBCDIC files in-place without converting to a DataFrame (no Spark required):

```scala
import za.co.absa.cobrix.cobol.processor.{CobolProcessor, CobolProcessorContext, RawRecordProcessor}

val count = CobolProcessor.builder
  .withCopybookContents(copybookContents)
  .withProcessingStrategy(CobolProcessingStrategy.InPlace)
  .withRecordProcessor { (record: Array[Byte], ctx: CobolProcessorContext) =>
    val value = ctx.copybook.getFieldValueByName("MY_FIELD", record, 0)
    // modify value ...
    ctx.copybook.setFieldValueByName("MY_FIELD", record, newValue, 0)
    record
  }
  .load(inputPath)
  .save(outputPath)
```

For parallel processing with Spark:

```scala
import za.co.absa.cobrix.spark.cobol.SparkCobolProcessor

SparkCobolProcessor.builder
  .withCopybookContents(copybookContents)
  .withProcessingStrategy(CobolProcessingStrategy.InPlace)
  .withRecordProcessor { (record: Array[Byte], ctx: CobolProcessorContext) =>
    // transformation logic
    record
  }
  .load(inputPath)
  .save(outputPath)
```

---

## Writing EBCDIC files

Writing DataFrames back to EBCDIC format is experimental:

```scala
df.write
  .format("cobol")
  .mode(SaveMode.Overwrite)
  .option("copybook_contents", copybookContents)
  .save("/output/path")
```

**Current limitations:**
- Multi-segment files are not supported.
- `REDEFINES` are ignored — only the first field in a REDEFINES group is written.
- Supported record formats: `F` (fixed) and `V` (variable with RDW).
- Supported types: `PIC X(n)`, `PIC S9(n)` with `DISPLAY`, `COMP`, `COMP-3`, `COMP-9`.

---

## Building an Uber Jar

```bash
# Scala 2.12, Spark 3.4.4
sbt -DSPARK_VERSION="3.4.4" ++2.12.21 assembly

# Scala 2.13, Spark 3.5.7
sbt -DSPARK_VERSION="3.5.7" ++2.13.18 assembly
```

The uber jar is written to `spark-cobol/target/scala-<version>/` with a `-bundle` suffix. Use it with:

```bash
spark-submit --jars spark-cobol_2.12_3.4-2.10.2-bundle.jar ...
```
