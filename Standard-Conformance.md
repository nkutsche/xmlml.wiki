This page provides an overview of the standard conformance by the X(ml)² project modules. To measure the conformance level the corresponding standard test suites are used as base for the test harnesses:

* The X(ml)² parser should be conform to the [XML recommendation](https://www.w3.org/TR/2008/REC-xml-20081126/). An indicator for the conformance level is the [XML Conformance testsuite](https://www.w3.org/XML/Test/).
* The [X(ml)² XPath Engine](XPath-Evaluation) has to respect the recommendation of the [XML Path Language (XPath) 3.1](https://www.w3.org/TR/xpath-31/). The leading testsuite for XPath conformance is the [QT3TS](https://github.com/w3c/qt3tests).

## XML Conformance

The XmlML parser supports the [XML 1.0 edition 5 recommendation](https://www.w3.org/TR/2008/REC-xml-20081126/). XML 1.1 or earlier edditions are not supported.

If the Maven test phase is invoked with the profile `xml-conformance` active (`mvn test -P xml-conformance`), a test harness based on the [W3C XML conformance testsuite](https://www.w3.org/XML/Test/) is invoked.

The test harness generates XSpec tests for each test cases of the XML testsuite. The XSpec test checks that:

* for wellformed test cases (valid or invalid)
    * the input can be parsed to a valid XmlML document (`exists(mlml:validate-xmlml(mlml:parse($path))/self::mlml:document)`). 
    * the input can be parsed and re-serialized without any change (`mlml:serialize(mlml:parse($path)) = fn:unparsed-text($path)`)
    * the function calls `$path => mlml:parse() => mlml:doc()` returns an XDM document which is equal to the result of the `fn:doc($path)`
* parsing the input for non-wellformed test cases   
    * causes an XmlML parser error
* parsing the input of test cases with optional errors 
    * causes an XmlML parser error or
    * has a valid XmlML document as result

### Testsuite Result Summary

There are only a view failing test cases which are not related to the basic restrictions of the XmlML parser (1.0 edition 5). Some of them may be fixed in future, a few are related to the concept using an underlying XSLT process for the parser. 

An overview of all test case results is generated and can be found [here](XML_Conformance).

## XPath Engine Conformance

If the Maven test phase is invoked with the profile `xpath-qt3-testsuite` active (`mvn test -P xpath-qt3-testsuite`), a test harness based on the [QT3TS](https://github.com/w3c/qt3tests) is invoked.

An overview of all test case results is generated and can be found [here](QT3TS_Conformance).

