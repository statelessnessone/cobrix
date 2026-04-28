# Cobrix Parameters Reference

This document covers every configuration option accepted by `spark-cobol` via `.option()`, as well as the parameters exposed by the `cobol-parser` standalone API.

## Table of Contents

- [Spark DataSource options](#spark-datasource-options)
  - [Copybook options](#copybook-options)
  - [File reading options](#file-reading-options)
  - [Record format options](#record-format-options)
  - [Fixed-length record options (F / FB)](#fixed-length-record-options-f--fb)
  - [Variable-length record options (V / VB)](#variable-length-record-options-v--vb)
  - [ASCII text file options (D / D2)](#ascii-text-file-options-d--d2)
  - [Copybook parsing options](#copybook-parsing-options)
  - [Data decoding options](#data-decoding-options)
  - [Schema and output options](#schema-and-output-options)
  - [FILLER handling options](#filler-handling-options)
  - [Record ID and helper field generation](#record-id-and-helper-field-generation)
  - [Multisegment and hierarchical options](#multisegment-and-hierarchical-options)
  - [Segment ID generation options](#segment-id-generation-options)
  - [Performance and locality options](#performance-and-locality-options)
  - [Debug options](#debug-options)
  - [Writer-only options](#writer-only-options)
  - [EBCDIC code pages](#ebcdic-code-pages)
- [cobol-parser standalone API parameters](#cobol-parser-standalone-api-parameters)
  - [CopybookParser.parse](#copybookparserparse)
  - [CommentPolicy](#commentpolicy)
  - [StringTrimmingPolicy](#stringtrimmingpolicy)
  - [FloatingPointFormat](#floatingpointformat)

---

## Spark DataSource options

All options are passed to `spark.read.format("cobol").option(key, value)`.

### Copybook options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `copybook` | String | — | Path to the copybook file. Supports HDFS, S3, and local paths. Prefix `file://` for local filesystem, `jar://` for a copybook bundled inside the application JAR. |
| `copybook_contents` | String | — | Inline copybook text. Use instead of `copybook` when the copybook is embedded in code. |

Exactly one of `copybook` or `copybook_contents` must be provided.

---

### File reading options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `paths` | String | — | Comma-separated list of input paths. Use instead of specifying the path in `.load()` when reading from multiple unrelated locations. |
| `file_start_offset` | Int | `0` | Number of bytes to skip at the beginning of each file before reading records. |
| `file_end_offset` | Int | `0` | Number of bytes to skip at the end of each file. |
| `record_start_offset` | Int | `0` | Number of bytes to skip at the beginning of each record before applying the copybook. |
| `record_end_offset` | Int | `0` | Number of bytes to skip at the end of each record after applying the copybook. |

---

### Record format options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `record_format` | String | `F` | Controls how the input file is split into records. Valid values: `F` (fixed length), `FB` (fixed block), `V` (variable length with RDW headers), `VB` (variable block with BDW + RDW headers), `D` (ASCII text, newline-delimited), `D2` (ASCII text with extended special character handling). See IBM documentation at https://www.ibm.com/docs/en/zos/2.4.0?topic=files-selecting-record-formats-non-vsam-data-sets. |

---

### Fixed-length record options (F / FB)

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `record_length` | Int | derived from copybook | Overrides the record length in bytes. Normally Cobrix derives this from the copybook. Useful for debugging or when the file has padding. |
| `block_length` | Int | — | For `FB` format: total block size in bytes. Must be a multiple of `record_length`. Cannot be used together with `records_per_block`. |
| `records_per_block` | Int | — | For `FB` format: number of records per block. Cannot be used together with `block_length`. |

---

### Variable-length record options (V / VB)

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `is_rdw_big_endian` | Boolean | `false` | When `true`, RDW headers are treated as big-endian. Inspect the first 2 bytes of the file: if they are `00 00`, use little-endian (false); otherwise use big-endian (true). |
| `is_rdw_part_of_record_length` | Boolean | `false` | When `true`, the 4-byte RDW header counts itself as part of the record length value. Equivalent to `rdw_adjustment = -4`. |
| `rdw_adjustment` | Int | `0` | Fixed byte adjustment applied to the record length read from the RDW header. Use when the RDW value and the actual record size differ by a constant. |
| `is_bdw_big_endian` | Boolean | `false` | For `VB` format: when `true`, Block Descriptor Word (BDW) headers are big-endian. |
| `bdw_adjustment` | Int | `0` | Fixed byte adjustment applied to the block length read from the BDW header. |
| `record_length_field` | String | — | A copybook field name (or arithmetic expression) that contains the length of each record. Use with `record_format = F` when the record length is encoded inside the record itself rather than in an RDW header. Arithmetic examples: `RECORD_LEN + 10`, `FIELD1 * 10 + 200`. |
| `record_length_map` | JSON String | — | A JSON object mapping `record_length_field` string values to their corresponding record lengths in bytes, e.g. `{"SEG1":100,"SEG2":200}`. Use `"_"` as the key for a default fallback size. |
| `record_extractor` | String | — | Fully qualified class name of a custom `RawRecordExtractor` implementation. Use this to handle proprietary file formats that are not covered by the built-in record formats. The class must also implement `Serializable`. |
| `re_additional_info` | String | `""` | An arbitrary string passed to the `additionalInfo` field of `RawRecordExtractorParameters` when constructing a custom record extractor. |
| `record_header_parser` | String | — | **Deprecated.** Fully qualified class name of a custom `RecordHeaderParser`. Use `record_extractor` instead. |
| `minimum_record_length` | Int | `1` | Records shorter than this value (in bytes) are skipped. |
| `maximum_record_length` | Int | unlimited | Records longer than this value (in bytes) are skipped. |
| `enable_indexes` | Boolean | `true` | Enables sparse index generation for multisegment variable-length files. Indexing enables parallel parsing. |
| `enable_index_cache` | Boolean | `true` | When `true`, computed indexes are cached in memory. Improves performance when the same files are processed more than once in a session. |

---

### ASCII text file options (D / D2)

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `is_text` | Boolean | `false` | When `true`, the file is treated as a text file where records are delimited by newline characters. For ASCII files with UTF-8 encoding only. |
| `ascii_charset` | String | `UTF-8` | Character set used to decode ASCII string fields. Any charset supported by `java.nio.charset` is valid, e.g. `US-ASCII`, `ISO-8859-1`, `UTF-8`. |
| `field_code_page:<page>` | String | — | Per-field code page override. The option key includes the code page name; the value is a comma-separated list of field names. Example: `.option("field_code_page:cp1256", "FIELD1, FIELD2")`. Multiple such options can be specified. |
| `minimum_record_length` | Int | `1` | Lines shorter than this value are skipped. Use to filter out EOF markers or blank lines. |

---

### Copybook parsing options

These options affect how the copybook itself is parsed, not the data.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `truncate_comments` | Boolean | `true` | When `true` (default), Cobrix ignores the first `comments_lbound` characters and all characters after `comments_ubound` on each copybook line (following COBOL column conventions). Set to `false` to read the entire line. |
| `comments_lbound` | Int | `6` | Number of leading characters on each copybook line treated as a comment/line-number area. Only used when `truncate_comments = true`. Corresponds to `commentsUpToChar` in `CommentPolicy`. |
| `comments_ubound` | Int | `72` | Characters at or beyond this column on each copybook line are ignored as a comment area. Only used when `truncate_comments = true`. Corresponds to `commentsAfterChar` in `CommentPolicy`. |

---

### Data decoding options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `encoding` | String | `ebcdic` | Top-level encoding of the data file. Valid values: `ebcdic`, `ascii`. |
| `ebcdic_code_page` | String | `common` | Code page to use for decoding EBCDIC string fields. See the [EBCDIC code pages](#ebcdic-code-pages) section for all valid values. |
| `ebcdic_code_page_class` | String | — | Fully qualified class name of a user-supplied `CodePage` implementation. Use when none of the built-in code pages matches your data. |
| `field_code_page:<page>` | String | — | Per-field EBCDIC code page override. Option key includes the code page; value is a comma-separated list of field names. |
| `is_utf16_big_endian` | Boolean | `true` | When `true` (default), UTF-16 encoded fields (`NATIONAL` / `PIC N`) are decoded as big-endian. |
| `floating_point_format` | String | `IBM` | Floating-point encoding format. Valid values: `IBM` (default), `IEEE754`, `IBM_little_endian`, `IEEE754_little_endian`. |
| `string_trimming_policy` | String | `both` | Controls trimming of string fields after decoding. Valid values: `both` (trim leading and trailing spaces), `left`, `right`, `none`, `keep_all` (retains control characters, for ASCII). |
| `display_pic_always_string` | Boolean | `false` | When `true`, fields with `DISPLAY` usage are always mapped to Spark `StringType`, preserving leading and trailing zeros. Incompatible with `strict_integral_precision`. |
| `strict_sign_overpunching` | Boolean | `true` | When `true`, sign overpunching (zone decimal encoding) is only allowed on signed number fields. When `false`, overpunched positive signs are accepted on unsigned fields. |
| `improved_null_detection` | Boolean | `true` | When `true`, `DISPLAY` fields consisting entirely of `0x00` bytes are treated as `null` rather than empty string. |
| `strict_integral_precision` | Boolean | `false` | When `true`, integral numeric fields are always mapped to `DecimalType` with exact precision, never to `Short`, `Int`, or `Long`. Incompatible with `display_pic_always_string`. |
| `binary_as_hex` | Boolean | `false` | When `true`, `PIC X` fields with `USAGE COMP` (binary) are represented as hexadecimal strings instead of Spark `BinaryType`. |
| `variable_size_occurs` | String | `max_size` | Controls how `OCCURS … DEPENDING ON` variable-size arrays are handled. `max_size` — array always occupies maximum possible space, record size is constant. `shift_record` — array only occupies space for actual elements, record size varies. `pad_record` — like `shift_record` but records are zero-padded back to the maximum size. Legacy boolean values `true`/`false` are still accepted as aliases for `shift_record`/`max_size`. |
| `occurs_mapping` | JSON String | — | Maps string values of a `DEPENDING ON` field to element counts. Example: `{"FIELD": {"X": 1, "Y": 2}}`. |

---

### Schema and output options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `schema_retention_policy` | String | `collapse_root` | When `collapse_root` (default), the single root-level GROUP is removed and its children become top-level DataFrame columns. When `keep_original`, the root GROUP is retained as a nested struct. |
| `non_terminals` | String | — | Comma-separated list of GROUP field names that should also appear in the schema as raw string fields. Cobrix adds an extra string column after each matching GROUP containing its raw string content. |
| `metadata` | String | `basic` | Controls how much metadata is attached to Spark schema fields. `false` — no metadata. `basic` — maxLength, minElements, maxElements. `extended` — also includes PIC picture clause and USAGE information. |
| `with_input_file_name_col` | String | — | When set, a column with the given name is added to each row containing the source file path. Only works for variable-length record files; for fixed-length files use Spark's built-in `input_file_name()`. |

---

### FILLER handling options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `drop_group_fillers` | Boolean | `false` | When `true`, GROUP-level `FILLER` fields are dropped from the output schema entirely. When `false` (default), they are renamed to `FILLER_1`, `FILLER_2`, etc. to keep column names unique. |
| `drop_value_fillers` | Boolean | `true` | When `true` (default), primitive (non-GROUP) `FILLER` fields are dropped. When `false`, they are retained in the schema. |
| `filler_naming_policy` | String | `sequence_numbers` | Strategy for renaming FILLER fields to avoid duplicate column names. `sequence_numbers` (default) — appends `_1`, `_2`, etc. `previous_field_name` — derives a name from the preceding field. |

---

### Record ID and helper field generation

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `generate_record_id` | Boolean | `false` | When `true`, three columns are prepended to every row: `File_Id` (unique integer per source file), `Record_Id` (sequential record number within the file), and `Record_Byte_Length` (raw byte length of the record). |
| `generate_record_bytes` | Boolean | `false` | When `true`, a `Record_Bytes` binary column is prepended to every row containing the raw bytes of the original unparsed record. |
| `generate_corrupt_fields` | Boolean | `false` | When `true`, a `_corrupt_fields` column is added containing the raw binary values of any fields Cobrix could not decode. |
| `debug` | String | `none` | Adds a raw-value debug column alongside every primitive field. `none` — disabled. `hex` — hex-encoded bytes. `binary` — binary-encoded bytes. `string` — ASCII string. The legacy value `true` is treated as `hex`. |

---

### Multisegment and hierarchical options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `segment_field` | String | — | Name of the copybook field that contains the segment identifier. Required for all multisegment features. The first record type in the file is treated as the root segment. |
| `segment_filter` | String | — | A single segment ID value (or comma-separated list of values) to extract. Records not matching the filter are skipped during parsing. |
| `redefine_segment_id_map:<n>` | String | — | Maps a REDEFINES group name to one or more segment ID values. Format: `"GROUP_FIELD => segId1,segId2"`. The `<n>` suffix must be a unique integer for each mapping entry (e.g. `redefine_segment_id_map:0`, `redefine_segment_id_map:1`). Both hyphen and underscore separators are accepted (`redefine-segment-id-map`). |
| `segment-children:<n>` | String | — | Defines parent-child relationships for automatic hierarchical reconstruction. Format: `"PARENT_FIELD => CHILD_FIELD1,CHILD_FIELD2"`. Requires `redefine_segment_id_map` to also be configured. Child segments become nested arrays within parent records. |
| `input_split_records` | Int | — | Target number of records per Spark partition for variable-length files. When not set, partitioning is size-based (see `input_split_size_mb`). |
| `input_split_size_mb` | Int | `100` | Target partition size in megabytes for variable-length files. |
| `record_header_name` | String | — | Name of a copybook GROUP that represents a file header. Cobrix offsets the read start by the header size and excludes it from the output schema. |
| `record_trailer_name` | String | — | Name of a copybook GROUP that represents a file trailer. Cobrix offsets the read end by the trailer size and excludes it from the output schema. |

---

### Segment ID generation options

These options instruct Cobrix to generate synthetic join-key columns for hierarchical data where the source records do not contain explicit parent identifiers.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `segment_id_level0` | String | — | Segment ID value identifying root-level records. When set, a `Seg_Id0` column is generated for each root record. |
| `segment_id_level1` | String | — | Segment ID value identifying first-level child records. Generates `Seg_Id1`. |
| `segment_id_level2` | String | — | Segment ID value for second-level children. Generates `Seg_Id2`. Additional levels (`level3`, `level4`, …) follow the same pattern. |
| `segment_id_prefix` | String | timestamp | Prefix prepended to each generated segment ID to make it globally unique across files. Defaults to the current timestamp formatted as `yyyyMMddHHmm_`. |

---

### Performance and locality options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `improve_locality` | Boolean | `true` | When `true`, Cobrix queries the filesystem (HDFS/S3) for the preferred physical locations of each index partition and passes them to Spark to maximise data-locality when scheduling tasks. Disable if the overhead is not offset by locality gains. |
| `optimize_allocation` | Boolean | `false` | When `true`, Cobrix redistributes records from busy nodes to newer nodes that joined the cluster after the file was written. Only effective when `improve_locality` is also `true`. Applies to HDFS only. |

---

### Debug options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `pedantic` | Boolean | `false` | When `true`, Cobrix throws an exception on any unrecognised option key. When `false` (default), unknown options are logged as errors but the job continues. |
| `debug_layout_positions` | Boolean | `false` | When `true`, Cobrix logs the layout positions table (field names, byte offsets, lengths) when opening a file. |
| `debug_ignore_file_size` | Boolean | `false` | When `true`, no exception is thrown if the total record size derived from the copybook does not match the file size. Useful when adjusting a copybook to match a data file. |
| `enable_self_checks` | Boolean | `false` | When `true`, Cobrix performs internal consistency checks (e.g. validating custom record extractor index compatibility). May impact performance on large datasets. |

---

### Writer-only options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `strict_schema` | Boolean | `true` | When `true`, an exception is thrown if a field exists in the copybook but is absent from the Spark DataFrame schema. Array count fields defined via `DEPENDING ON` are auto-generated and are never required in the schema. |

---

### EBCDIC code pages

Passed as the value of the `ebcdic_code_page` option.

| Value | CCSID | Description |
|-------|-------|-------------|
| `common` | — | Default. Decodes only characters common across all EBCDIC code pages (basic Latin, digits, punctuation). |
| `common_extended` | — | Like `common` but also decodes non-printable characters (codes below ASCII 32). |
| `cp037` | 037 | Australia, Brazil, Canada, New Zealand, Portugal, South Africa, USA. |
| `cp037_extended` | 037 | Like `cp037` with non-printable characters. |
| `cp273` | 273 | Germany, Austria. |
| `cp274` | 274 | Belgium. |
| `cp275` | 275 | Brazil. |
| `cp277` | 277 | Denmark, Norway. |
| `cp278` | 278 | Finland, Sweden. |
| `cp280` | 280 | Italy. |
| `cp284` | 284 | Spain, Latin America. |
| `cp285` | 285 | United Kingdom. |
| `cp297` | 297 | France. |
| `cp300` | 300 | Japanese Extended (double-byte). |
| `cp500` | 500 | Belgium, Canada, Switzerland, International. |
| `cp838` | 838 | Thailand (double-byte). |
| `cp870` | 870 | Central/Eastern Europe (Latin-2). |
| `cp875` | 875 | Greece. |
| `cp1025` | 1025 | Cyrillic. |
| `cp1047` | 1047 | Latin-1 / Open System. |
| `cp1140` | 1140 | Like `cp037` with Euro sign (€). |
| `cp1141` | 1141 | Like `cp273` with Euro sign (€). |
| `cp1142` | 1142 | Like `cp277` with Euro sign (€). |
| `cp1143` | 1143 | Like `cp278` with Euro sign (€). |
| `cp1144` | 1144 | Like `cp280` with Euro sign (€). |
| `cp1145` | 1145 | Like `cp284` with Euro sign (€). |
| `cp1147` | 1147 | Like `cp297` with Euro sign (€). |
| `cp1148` | 1148 | Like `cp500` with Euro sign (€). |
| `cp1160` | 1160 | Like `cp838` with Euro sign at position 0xFE. |
| `cp1364` | 1364 | Korean (double-byte, experimental). |
| `cp1388` | 1388 | Simplified Chinese (double-byte, experimental). |

---

## cobol-parser standalone API parameters

The `cobol-parser` module can be used without Spark. Its primary entry point is `CopybookParser`.

### CopybookParser.parse

```scala
CopybookParser.parse(
  copyBookContents:         String,
  dataEncoding:             Encoding           = EBCDIC,
  dropGroupFillers:         Boolean            = false,
  dropValueFillers:         Boolean            = true,
  fillerNamingPolicy:       FillerNamingPolicy = FillerNamingPolicy.SequenceNumbers,
  segmentRedefines:         List[String]       = Nil,
  fieldParentMap:           Map[String, String] = Map.empty,
  stringTrimmingPolicy:     StringTrimmingPolicy = StringTrimmingPolicy.TrimBoth,
  commentPolicy:            CommentPolicy      = CommentPolicy(),
  strictSignOverpunch:      Boolean            = true,
  improvedNullDetection:    Boolean            = false,
  strictIntegralPrecision:  Boolean            = false,
  decodeBinaryAsHex:        Boolean            = false,
  ebcdicCodePage:           CodePage           = CodePageCommon(),
  asciiCharset:             Charset            = StandardCharsets.UTF_8,
  isUtf16BigEndian:         Boolean            = true,
  floatingPointFormat:      FloatingPointFormat = FloatingPointFormat.IBM,
  nonTerminals:             Seq[String]        = Seq.empty,
  occursHandlers:           Map[String, Map[String, Int]] = Map.empty,
  debugFieldsPolicy:        DebugFieldsPolicy  = DebugFieldsPolicy.NoDebug,
  fieldCodePageMap:         Map[String, String] = Map.empty
): CopybookAST
```

A simplified variant with sensible defaults is available for most use cases:

```scala
CopybookParser.parseSimple(copyBookContents: String): CopybookAST
```

#### Parameter descriptions

| Parameter | Description |
|-----------|-------------|
| `copyBookContents` | The full text of the COBOL copybook. |
| `dataEncoding` | `EBCDIC` (default) or `ASCII`. Controls how string and numeric fields are decoded from bytes. |
| `dropGroupFillers` | When `true`, GROUP FILLERs are flagged as fillers (`isFiller = true`) rather than renamed. |
| `dropValueFillers` | When `true`, primitive FILLER fields are flagged as fillers rather than renamed. |
| `fillerNamingPolicy` | How renamed FILLER fields are named. `SequenceNumbers` (default) appends `_1`, `_2`, etc.; `PreviousFieldName` derives the name from the preceding field. |
| `segmentRedefines` | List of GROUP field names that are segment-level REDEFINES. Used by the Spark layer; normally not needed when calling the parser directly. |
| `fieldParentMap` | Map from child field names to their parent segment REDEFINES field names. Used for hierarchical reconstruction. |
| `stringTrimmingPolicy` | See [StringTrimmingPolicy](#stringtrimmingpolicy). |
| `commentPolicy` | See [CommentPolicy](#commentpolicy). |
| `strictSignOverpunch` | When `true`, sign overpunching is only accepted on explicitly signed (`PIC S9`) fields. |
| `improvedNullDetection` | When `true`, fields consisting entirely of `0x00` bytes are decoded as `null`. |
| `strictIntegralPrecision` | When `true`, integral numeric types always use `Decimal` rather than native integer types. |
| `decodeBinaryAsHex` | When `true`, `PIC X COMP` binary fields are decoded to hex strings. |
| `ebcdicCodePage` | A `CodePage` instance used to convert EBCDIC bytes to Unicode. |
| `asciiCharset` | The `java.nio.charset.Charset` used to decode ASCII string fields. |
| `isUtf16BigEndian` | When `true` (default), `NATIONAL`/`PIC N` fields are decoded as big-endian UTF-16. |
| `floatingPointFormat` | See [FloatingPointFormat](#floatingpointformat). |
| `nonTerminals` | GROUP field names that should also produce an extra raw string column in the output. |
| `occursHandlers` | Map used for `OCCURS … DEPENDING ON` fields with string keys: maps field name → (string value → element count). |
| `debugFieldsPolicy` | `NoDebug` (default), `HexValue`, `RawValue`, or `StringValue`. Adds a companion debug column to every primitive field. |
| `fieldCodePageMap` | Map from field name to EBCDIC code page name for per-field code page overrides. |

---

### CommentPolicy

```scala
case class CommentPolicy(
  truncateComments: Boolean = true,
  commentsUpToChar: Int     = 6,
  commentsAfterChar: Int    = 72
)
```

| Field | Default | Description |
|-------|---------|-------------|
| `truncateComments` | `true` | When `true`, each copybook line is sliced to `[commentsUpToChar, commentsAfterChar)` before parsing, discarding line-number and comment areas per COBOL column conventions. |
| `commentsUpToChar` | `6` | Index of the first character of the code area (0-based). Characters before this index are discarded. Set to `0` to keep all leading characters. |
| `commentsAfterChar` | `72` | Index one past the last character of the code area. Characters at or after this index are discarded. Set to a large number (or `-1`) to keep all trailing characters. |

When `truncateComments = false`, the full line text is passed to the parser unchanged.

---

### StringTrimmingPolicy

Defined in `za.co.absa.cobrix.cobol.parser.policies.StringTrimmingPolicy`.

| Value | Description |
|-------|-------------|
| `TrimBoth` | Trim leading and trailing whitespace (spaces, EBCDIC spaces). This is the default. |
| `TrimLeft` | Trim leading whitespace only. |
| `TrimRight` | Trim trailing whitespace only. |
| `TrimNone` | Do not trim. Whitespace is preserved. |
| `KeepAll` | Do not trim and also preserve control characters. Intended for ASCII files where control characters are meaningful. |

Spark option equivalent: `string_trimming_policy` with values `both`, `left`, `right`, `none`, `keep_all`.

---

### FloatingPointFormat

Defined in `za.co.absa.cobrix.cobol.parser.decoders.FloatingPointFormat`.

| Value | Description |
|-------|-------------|
| `IBM` | IBM hexadecimal floating-point (HFP), big-endian. This is the default for mainframe data. |
| `IEEE754` | Standard IEEE 754 floating-point, big-endian. |
| `IBM_little_endian` | IBM HFP, little-endian. |
| `IEEE754_little_endian` | IEEE 754, little-endian. |

Spark option equivalent: `floating_point_format` with values `IBM`, `IEEE754`, `IBM_little_endian`, `IEEE754_little_endian`.
