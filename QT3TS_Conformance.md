## QT3TS Conformance Summary

This page provides an overview of the QT3TS X(ml)² XPath engine test harness results. The QT3Testsuite contains a huge number of XPath and XQuery test cases. Some of them are relevant for the X(ml)² XPath engine, some not (e.g. XQuery tests) and some are skipped for other reasons. This page(s) lists all QT3TS test cases and the exclude reasons for those that are skipped.

For performance improvements the test cases of the QT3TS are splitted into test groups by subjects. Each test group has its own page, listing all test cases. This page just provides a summary.

| Test Group | Tests | Passed | Skipped |
| --- | --- | --- | --- |
| All groups | 31819 | 22041 | 9778 |
| [Functions](QT3TS_Conformance-fn) | 11133 | 9657 | 1476 |
| [Map-Functions](QT3TS_Conformance-map) | 220 | 219 | 1 |
| [Array-Functions](QT3TS_Conformance-array) | 209 | 183 | 26 |
| [Math-Functions](QT3TS_Conformance-math) | 149 | 149 | 0 |
| [Operators](QT3TS_Conformance-op) | 4366 | 3544 | 822 |
| [Basic XPath Language](QT3TS_Conformance-prod) | 12207 | 7038 | 5169 |
| [Use Cases and Applications](QT3TS_Conformance-app) | 2157 | 942 | 1215 |
| [XSD-Features](QT3TS_Conformance-xs) | 164 | 137 | 27 |
| [Serializations](QT3TS_Conformance-method) | 343 | 0 | 343 |
| [Miscellaneous](QT3TS_Conformance-misc) | 871 | 172 | 699 |

## Ignore Reasons

The following table gives an overview of all reasons to exclude a test case of the QT3 Testsuite from being executed. The reasons are referanced on the detail pages by there *Reason Code*.

| Reason Code | Description | Number of Ignored Tests |
| --- | --- | --- |
| `OTH-CMT` | The test case contains a bad construct of nested comments. Comments nested in comments are ignored by the XPM parser. | 1 |
| `SHE-XQY` | The test case requires dynamic XQuery evaluation. This is not supported by the underlying Saxon-HE. | 74 |
| `BBO-CPP` | Issue with cp protocol: see https://github.com/cmarchand/cp-protocol/issues/1 | 12 |
| `BBO-TSB` | There is a known bug in the QT3 testsuite: https://github.com/w3c/qt3tests/issues/64 | 2 |
| `BBO-FOUT` | Saxon-HE throws FOUT1170 instead of FOUT1190! See https://saxonica.plan.io/issues/5952#note-8 | 1 |
| `SHE-LNG` | The test case assumes a specific language support. The underlying Saxon-HE does not support out of the box other languages than "en". | 18 |
| `RES-XML1-1` | The test case applies to XML 1.1. X(ml)² does not support XML version 1.1 | 33 |
| `RES-STY` | The test case requires static type analyzes. Static typing is not supported by the X(ml)² XPath engine | 75 |
| `OTH-MEM` | This test cases leads to a unresolved Java heap size problem. | 1 |
| `RES-XP1` | The test case has to be evaluated in the XPath 1.0 compatibility mode. XPath 1.0 compatibility mode is not supported by the X(ml)² XPath engine. | 5 |
| `SHE-XSD` | The test case requires Schema-awareness. This is not supported by the underlying Saxon-HE. | 959 |
| `SHE-UNC` | This test case requires a unicode normalization form "FULLY-NORMALIZED" This is not supported by the underlying Saxon processor: "Saxon supports normalization forms NFC, NFD, NFKC, and NFKD" (https://www.saxonica.com/documentation12/index.html#!functions/fn/normalize-unicode). | 2 |
| `RES-XP3-1` | The test case is not applied for the XPath 3.1 specification. The X(ml)² XPath engine supports only XPath 3.1. | 9330 |
| `TST-ENV` | This test case requires a specific environment variable. As it is hard to ensure that an env variable is set by the calling system, this test case is ignored. | 1 |
| `SHE-COL_1` | The test case requires support of the advanced UCA collation format. The underlying Saxon-HE does not support this. | 31 |
| `SHE-COL_2` | This test case requires a specific collation format. The underlying Saxon-HE does not support this collation format. See https://www.saxonica.com/html/documentation12/localization/unicode-collation-algorithm/index.html. | 22 |
| `TST-SUT` | The test case an active Saxon feature Feature.STABLE_UNPARSED_TEXT. This feature leads to problems in the test harness. | 2 |
| `TST-XSLT` | This testcase handles behavior of the processor if XSLT is not supported. The feature XSLT by the XPath engine is always active. | 4 |

Find the details of the skipped test cases for each test group:

* [Functions](QT3TS_Conformance-fn)
* [Map-Functions](QT3TS_Conformance-map)
* [Array-Functions](QT3TS_Conformance-array)
* [Math-Functions](QT3TS_Conformance-math)
* [Operators](QT3TS_Conformance-op)
* [Basic XPath Language](QT3TS_Conformance-prod)
* [Use Cases and Applications](QT3TS_Conformance-app)
* [XSD-Features](QT3TS_Conformance-xs)
* [Serializations](QT3TS_Conformance-method)
* [Miscellaneous](QT3TS_Conformance-misc)
