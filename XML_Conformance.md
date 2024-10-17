## XML Conformance Summary

This page provides an overview of the XML conformance test harness results. The [XML conformance testsuite](https://www.w3.org/XML/Test/) contains a huge number of XML test cases. Some of them are relevant for the X(ml)² XPath engine, some not (e.g. XQuery tests) and some are skipped for other reasons. This page(s) lists all QT3TS test cases and the exclude reasons for those that are skipped.

| Test Group | Tests | Passed | Skipped |
| --- | --- | --- | --- |
| All groups | 4094 | 3326 | 768 |

## Ignore Reasons

The following table gives an overview of all reasons to exclude a test case of the QT3 Testsuite from being executed. The reasons are referanced on the detail pages by there *Reason Code*.

| Reason Code | Description | Number of Ignored Tests |
| --- | --- | --- |
| `SA_1` | WFC Constraint for standalone='yes' is not implemented yet. | 3 |
| `SA_2` | Laxity of VC Constraint regarding not declared entities is not implemented yet. The XmlML parser requires always that a named entity is declared in any case (except of the pre defined entities lt, amp, gt, quot and apos). | 1 |
| `XML-E5` | The test case rules only for one of the earlier editions than the fifth of the XML 1.0 recommendation. | 313 |
| `PE_1` | The basic architecture of the internal DTD parser can not handle invalid usage of parameter entities. | 8 |
| `BIN_1` | This test case is related of missplaced BOMs. As XSLT is not able to work on binary level, the parser depends on the implementation of the unparsed-text() function here. | 4 |
| `BIN_2` | The test contains a combination of characters which is interpreted by the unparsed-text() function as a single character. The character comibnation is a well-formed element name since XML Edition 5, but the single character not.  | 2 |
| `XML1-1` | The test case rules only for the XML version 1.1. The XmlML parser supports XML 1.0 only. | 437 |

## Ignored Test Cases

The following table lists all test case (of the given test group) that are marked as pending. The reason are referenced by a reason code which can be looked up in the table above.

| Test-ID | Description | Ignore Reason Code |
| --- | --- | --- |
| `not-wf-sa-140` | Character '&#x309a;' is a CombiningChar, not a Letter, and so may not begin a name. Expected an error message | `XML-E5` |
| `not-wf-sa-141` | Character #x0E5C is not legal in XML names. Expected an error message | `XML-E5` |
| `invalid--005` | Tests the "Proper Declaration/PE Nesting" validity constraint by fragmenting an element declaration between two parameter entities. parsing and serialize No change after parsed and serialized | `PE_1` |
| `invalid--005` | Tests the "Proper Declaration/PE Nesting" validity constraint by fragmenting an element declaration between two parameter entities. DOM comparision XMLML as XDM | `PE_1` |
| `invalid--006` | Tests the "Proper Declaration/PE Nesting" validity constraint by fragmenting an element declaration between two parameter entities. parsing and serialize No change after parsed and serialized | `PE_1` |
| `invalid--006` | Tests the "Proper Declaration/PE Nesting" validity constraint by fragmenting an element declaration between two parameter entities. DOM comparision XMLML as XDM | `PE_1` |
| `invalid-not-sa-022` | Test the "Proper Conditional Section/ PE Nesting" validity constraint. parsing and serialize No change after parsed and serialized | `PE_1` |
| `invalid-not-sa-022` | Test the "Proper Conditional Section/ PE Nesting" validity constraint. DOM comparision XMLML as XDM | `PE_1` |
| `not-wf-sa03` | Tests the Entity Declared WFC, ensuring that a reference to externally defined entity causes a well-formedness error. Expected an error message | `SA_1` |
| `ibm-not-wf-P32-ibm32n09.xml` | This is test violates WFC: Entity Declared in P68. The standalone document declaration has the value yes, BUT there is an external markup declaration of an entity (other than amp, lt, gt, apos, quot), and references to this entity appear in the document. Expected an error message | `SA_1` |
| `ibm-not-wf-P68-ibm68n06.xml` | Tests EntityRef which is against P68 WFC: Entity Declared. The entity with the name "aaa" in the EntityRef in the AttValue in the STag of the element "root" is externally declared, but standalone is "yes". Expected an error message | `SA_1` |
| `ibm-not-wf-P85-ibm85n03.xml` | Tests BaseChar with an illegal character. The character #x0132 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n04.xml` | Tests BaseChar with an illegal character. The character #x0133 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n05.xml` | Tests BaseChar with an illegal character. The character #x013F occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n06.xml` | Tests BaseChar with an illegal character. The character #x0140 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n07.xml` | Tests BaseChar with an illegal character. The character #x0149 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n08.xml` | Tests BaseChar with an illegal character. The character #x017F occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n09.xml` | Tests BaseChar with an illegal character. The character #x01c4 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n10.xml` | Tests BaseChar with an illegal character. The character #x01CC occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n100.xml` | Tests BaseChar with an illegal character. The character #x0BB6 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n101.xml` | Tests BaseChar with an illegal character. The character #x0BBA occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n102.xml` | Tests BaseChar with an illegal character. The character #x0C0D occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n103.xml` | Tests BaseChar with an illegal character. The character #x0C11 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n104.xml` | Tests BaseChar with an illegal character. The character #x0C29 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n105.xml` | Tests BaseChar with an illegal character. The character #x0C34 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n106.xml` | Tests BaseChar with an illegal character. The character #x0C5F occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n107.xml` | Tests BaseChar with an illegal character. The character #x0C62 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n108.xml` | Tests BaseChar with an illegal character. The character #x0C8D occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n109.xml` | Tests BaseChar with an illegal character. The character #x0C91 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n11.xml` | Tests BaseChar with an illegal character. The character #x01F1 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n110.xml` | Tests BaseChar with an illegal character. The character #x0CA9 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n111.xml` | Tests BaseChar with an illegal character. The character #x0CB4 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n112.xml` | Tests BaseChar with an illegal character. The character #x0CBA occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n113.xml` | Tests BaseChar with an illegal character. The character #x0CDF occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n114.xml` | Tests BaseChar with an illegal character. The character #x0CE2 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n115.xml` | Tests BaseChar with an illegal character. The character #x0D0D occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n116.xml` | Tests BaseChar with an illegal character. The character #x0D11 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n117.xml` | Tests BaseChar with an illegal character. The character #x0D29 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n118.xml` | Tests BaseChar with an illegal character. The character #x0D3A occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n119.xml` | Tests BaseChar with an illegal character. The character #x0D62 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n12.xml` | Tests BaseChar with an illegal character. The character #x01F3 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n120.xml` | Tests BaseChar with an illegal character. The character #x0E2F occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n121.xml` | Tests BaseChar with an illegal character. The character #x0E31 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n122.xml` | Tests BaseChar with an illegal character. The character #x0E34 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n123.xml` | Tests BaseChar with an illegal character. The character #x0E46 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n124.xml` | Tests BaseChar with an illegal character. The character #x0E83 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n125.xml` | Tests BaseChar with an illegal character. The character #x0E85 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n126.xml` | Tests BaseChar with an illegal character. The character #x0E89 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n127.xml` | Tests BaseChar with an illegal character. The character #x0E8B occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n128.xml` | Tests BaseChar with an illegal character. The character #x0E8E occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n129.xml` | Tests BaseChar with an illegal character. The character #x0E98 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n13.xml` | Tests BaseChar with an illegal character. The character #x01F6 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n130.xml` | Tests BaseChar with an illegal character. The character #x0EA0 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n131.xml` | Tests BaseChar with an illegal character. The character #x0EA4 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n132.xml` | Tests BaseChar with an illegal character. The character #x0EA6 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n133.xml` | Tests BaseChar with an illegal character. The character #x0EA8 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n134.xml` | Tests BaseChar with an illegal character. The character #x0EAC occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n135.xml` | Tests BaseChar with an illegal character. The character #x0EAF occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n136.xml` | Tests BaseChar with an illegal character. The character #x0EB1 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n137.xml` | Tests BaseChar with an illegal character. The character #x0EB4 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n138.xml` | Tests BaseChar with an illegal character. The character #x0EBE occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n139.xml` | Tests BaseChar with an illegal character. The character #x0EC5 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n14.xml` | Tests BaseChar with an illegal character. The character #x01F9 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n140.xml` | Tests BaseChar with an illegal character. The character #x0F48 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n141.xml` | Tests BaseChar with an illegal character. The character #x0F6A occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n142.xml` | Tests BaseChar with an illegal character. The character #x10C6 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n143.xml` | Tests BaseChar with an illegal character. The character #x10F7 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n144.xml` | Tests BaseChar with an illegal character. The character #x1011 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n145.xml` | Tests BaseChar with an illegal character. The character #x1104 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n146.xml` | Tests BaseChar with an illegal character. The character #x1108 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n147.xml` | Tests BaseChar with an illegal character. The character #x110A occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n148.xml` | Tests BaseChar with an illegal character. The character #x110D occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n149.xml` | Tests BaseChar with an illegal character. The character #x113B occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n15.xml` | Tests BaseChar with an illegal character. The character #x01F9 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n150.xml` | Tests BaseChar with an illegal character. The character #x113F occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n151.xml` | Tests BaseChar with an illegal character. The character #x1141 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n152.xml` | Tests BaseChar with an illegal character. The character #x114D occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n153.xml` | Tests BaseChar with an illegal character. The character #x114f occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n154.xml` | Tests BaseChar with an illegal character. The character #x1151 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n155.xml` | Tests BaseChar with an illegal character. The character #x1156 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n156.xml` | Tests BaseChar with an illegal character. The character #x115A occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n157.xml` | Tests BaseChar with an illegal character. The character #x1162 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n158.xml` | Tests BaseChar with an illegal character. The character #x1164 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n159.xml` | Tests BaseChar with an illegal character. The character #x1166 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n16.xml` | Tests BaseChar with an illegal character. The character #x0230 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n160.xml` | Tests BaseChar with an illegal character. The character #x116B occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n161.xml` | Tests BaseChar with an illegal character. The character #x116F occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n162.xml` | Tests BaseChar with an illegal character. The character #x1174 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n163.xml` | Tests BaseChar with an illegal character. The character #x119F occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n164.xml` | Tests BaseChar with an illegal character. The character #x11AC occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n165.xml` | Tests BaseChar with an illegal character. The character #x11B6 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n166.xml` | Tests BaseChar with an illegal character. The character #x11B9 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n167.xml` | Tests BaseChar with an illegal character. The character #x11BB occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n168.xml` | Tests BaseChar with an illegal character. The character #x11C3 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n169.xml` | Tests BaseChar with an illegal character. The character #x11F1 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n17.xml` | Tests BaseChar with an illegal character. The character #x02AF occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n170.xml` | Tests BaseChar with an illegal character. The character #x11FA occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n171.xml` | Tests BaseChar with an illegal character. The character #x1E9C occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n172.xml` | Tests BaseChar with an illegal character. The character #x1EFA occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n173.xml` | Tests BaseChar with an illegal character. The character #x1F16 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n174.xml` | Tests BaseChar with an illegal character. The character #x1F1E occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n175.xml` | Tests BaseChar with an illegal character. The character #x1F46 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n176.xml` | Tests BaseChar with an illegal character. The character #x1F4F occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n177.xml` | Tests BaseChar with an illegal character. The character #x1F58 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n178.xml` | Tests BaseChar with an illegal character. The character #x1F5A occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n179.xml` | Tests BaseChar with an illegal character. The character #x1F5C occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n18.xml` | Tests BaseChar with an illegal character. The character #x02CF occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n180.xml` | Tests BaseChar with an illegal character. The character #x1F5E occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n181.xml` | Tests BaseChar with an illegal character. The character #x1F7E occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n182.xml` | Tests BaseChar with an illegal character. The character #x1FB5 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n183.xml` | Tests BaseChar with an illegal character. The character #x1FBD occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n184.xml` | Tests BaseChar with an illegal character. The character #x1FBF occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n185.xml` | Tests BaseChar with an illegal character. The character #x1FC5 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n186.xml` | Tests BaseChar with an illegal character. The character #x1FCD occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n187.xml` | Tests BaseChar with an illegal character. The character #x1FD5 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n188.xml` | Tests BaseChar with an illegal character. The character #x1FDC occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n189.xml` | Tests BaseChar with an illegal character. The character #x1FED occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n19.xml` | Tests BaseChar with an illegal character. The character #x0387 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n190.xml` | Tests BaseChar with an illegal character. The character #x1FF5 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n191.xml` | Tests BaseChar with an illegal character. The character #x1FFD occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n192.xml` | Tests BaseChar with an illegal character. The character #x2127 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n193.xml` | Tests BaseChar with an illegal character. The character #x212F occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n194.xml` | Tests BaseChar with an illegal character. The character #x2183 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n195.xml` | Tests BaseChar with an illegal character. The character #x3095 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n196.xml` | Tests BaseChar with an illegal character. The character #x30FB occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n197.xml` | Tests BaseChar with an illegal character. The character #x312D occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n198.xml` | Tests BaseChar with an illegal character. The character #xD7A4 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n20.xml` | Tests BaseChar with an illegal character. The character #x038B occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n21.xml` | Tests BaseChar with an illegal character. The character #x03A2 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n22.xml` | Tests BaseChar with an illegal character. The character #x03CF occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n23.xml` | Tests BaseChar with an illegal character. The character #x03D7 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n24.xml` | Tests BaseChar with an illegal character. The character #x03DD occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n25.xml` | Tests BaseChar with an illegal character. The character #x03E1 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n26.xml` | Tests BaseChar with an illegal character. The character #x03F4 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n27.xml` | Tests BaseChar with an illegal character. The character #x040D occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n28.xml` | Tests BaseChar with an illegal character. The character #x0450 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n29.xml` | Tests BaseChar with an illegal character. The character #x045D occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n30.xml` | Tests BaseChar with an illegal character. The character #x0482 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n31.xml` | Tests BaseChar with an illegal character. The character #x04C5 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n32.xml` | Tests BaseChar with an illegal character. The character #x04C6 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n33.xml` | Tests BaseChar with an illegal character. The character #x04C9 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n34.xml` | Tests BaseChar with an illegal character. The character #x04EC occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n35.xml` | Tests BaseChar with an illegal character. The character #x04ED occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n36.xml` | Tests BaseChar with an illegal character. The character #x04F6 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n37.xml` | Tests BaseChar with an illegal character. The character #x04FA occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n38.xml` | Tests BaseChar with an illegal character. The character #x0557 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n39.xml` | Tests BaseChar with an illegal character. The character #x0558 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n40.xml` | Tests BaseChar with an illegal character. The character #x0587 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n41.xml` | Tests BaseChar with an illegal character. The character #x05EB occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n42.xml` | Tests BaseChar with an illegal character. The character #x05F3 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n43.xml` | Tests BaseChar with an illegal character. The character #x0620 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n44.xml` | Tests BaseChar with an illegal character. The character #x063B occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n45.xml` | Tests BaseChar with an illegal character. The character #x064B occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n46.xml` | Tests BaseChar with an illegal character. The character #x06B8 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n47.xml` | Tests BaseChar with an illegal character. The character #x06BF occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n48.xml` | Tests BaseChar with an illegal character. The character #x06CF occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n49.xml` | Tests BaseChar with an illegal character. The character #x06D4 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n50.xml` | Tests BaseChar with an illegal character. The character #x06D6 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n51.xml` | Tests BaseChar with an illegal character. The character #x06E7 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n52.xml` | Tests BaseChar with an illegal character. The character #x093A occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n53.xml` | Tests BaseChar with an illegal character. The character #x093E occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n54.xml` | Tests BaseChar with an illegal character. The character #x0962 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n55.xml` | Tests BaseChar with an illegal character. The character #x098D occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n56.xml` | Tests BaseChar with an illegal character. The character #x0991 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n57.xml` | Tests BaseChar with an illegal character. The character #x0992 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n58.xml` | Tests BaseChar with an illegal character. The character #x09A9 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n59.xml` | Tests BaseChar with an illegal character. The character #x09B1 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n60.xml` | Tests BaseChar with an illegal character. The character #x09B5 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n61.xml` | Tests BaseChar with an illegal character. The character #x09BA occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n62.xml` | Tests BaseChar with an illegal character. The character #x09DE occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n63.xml` | Tests BaseChar with an illegal character. The character #x09E2 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n64.xml` | Tests BaseChar with an illegal character. The character #x09F2 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n65.xml` | Tests BaseChar with an illegal character. The character #x0A0B occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n66.xml` | Tests BaseChar with an illegal character. The character #x0A11 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n67.xml` | Tests BaseChar with an illegal character. The character #x0A29 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n68.xml` | Tests BaseChar with an illegal character. The character #x0A31 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n69.xml` | Tests BaseChar with an illegal character. The character #x0A34 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n70.xml` | Tests BaseChar with an illegal character. The character #x0A37 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n71.xml` | Tests BaseChar with an illegal character. The character #x0A3A occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n72.xml` | Tests BaseChar with an illegal character. The character #x0A5D occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n73.xml` | Tests BaseChar with an illegal character. The character #x0A70 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n74.xml` | Tests BaseChar with an illegal character. The character #x0A75 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n75.xml` | Tests BaseChar with an illegal character. The character #xA84 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n76.xml` | Tests BaseChar with an illegal character. The character #x0ABC occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n77.xml` | Tests BaseChar with an illegal character. The character #x0A92 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n78.xml` | Tests BaseChar with an illegal character. The character #x0AA9 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n79.xml` | Tests BaseChar with an illegal character. The character #x0AB1 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n80.xml` | Tests BaseChar with an illegal character. The character #x0AB4 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n81.xml` | Tests BaseChar with an illegal character. The character #x0ABA occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n82.xml` | Tests BaseChar with an illegal character. The character #x0B04 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n83.xml` | Tests BaseChar with an illegal character. The character #x0B0D occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n84.xml` | Tests BaseChar with an illegal character. The character #x0B11 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n85.xml` | Tests BaseChar with an illegal character. The character #x0B29 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n86.xml` | Tests BaseChar with an illegal character. The character #x0B31 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n87.xml` | Tests BaseChar with an illegal character. The character #x0B34 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n88.xml` | Tests BaseChar with an illegal character. The character #x0B3A occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n89.xml` | Tests BaseChar with an illegal character. The character #x0B3E occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n90.xml` | Tests BaseChar with an illegal character. The character #x0B5E occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n91.xml` | Tests BaseChar with an illegal character. The character #x0B62 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n92.xml` | Tests BaseChar with an illegal character. The character #x0B8B occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n93.xml` | Tests BaseChar with an illegal character. The character #x0B91 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n94.xml` | Tests BaseChar with an illegal character. The character #x0B98 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n95.xml` | Tests BaseChar with an illegal character. The character #x0B9B occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n96.xml` | Tests BaseChar with an illegal character. The character #x0B9D occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n97.xml` | Tests BaseChar with an illegal character. The character #x0BA0 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n98.xml` | Tests BaseChar with an illegal character. The character #x0BA7 occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P85-ibm85n99.xml` | Tests BaseChar with an illegal character. The character #x0BAB occurs as the first character of the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P86-ibm86n01.xml` | Tests Ideographic with an illegal character. The character #x4CFF occurs as the first character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P86-ibm86n02.xml` | Tests Ideographic with an illegal character. The character #x9FA6 occurs as the first character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P86-ibm86n03.xml` | Tests Ideographic with an illegal character. The character #x3008 occurs as the first character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P86-ibm86n04.xml` | Tests Ideographic with an illegal character. The character #x302A occurs as the first character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n01.xml` | Tests CombiningChar with an illegal character. The character #x02FF occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n02.xml` | Tests CombiningChar with an illegal character. The character #x0346 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n03.xml` | Tests CombiningChar with an illegal character. The character #x0362 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n04.xml` | Tests CombiningChar with an illegal character. The character #x0487 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n05.xml` | Tests CombiningChar with an illegal character. The character #x05A2 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n06.xml` | Tests CombiningChar with an illegal character. The character #x05BA occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n07.xml` | Tests CombiningChar with an illegal character. The character #x05BE occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n08.xml` | Tests CombiningChar with an illegal character. The character #x05C0 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n09.xml` | Tests CombiningChar with an illegal character. The character #x05C3 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n10.xml` | Tests CombiningChar with an illegal character. The character #x0653 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n11.xml` | Tests CombiningChar with an illegal character. The character #x06B8 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n12.xml` | Tests CombiningChar with an illegal character. The character #x06B9 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n13.xml` | Tests CombiningChar with an illegal character. The character #x06E9 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n14.xml` | Tests CombiningChar with an illegal character. The character #x06EE occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n15.xml` | Tests CombiningChar with an illegal character. The character #x0904 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n16.xml` | Tests CombiningChar with an illegal character. The character #x093B occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n17.xml` | Tests CombiningChar with an illegal character. The character #x094E occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n18.xml` | Tests CombiningChar with an illegal character. The character #x0955 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n19.xml` | Tests CombiningChar with an illegal character. The character #x0964 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n20.xml` | Tests CombiningChar with an illegal character. The character #x0984 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n21.xml` | Tests CombiningChar with an illegal character. The character #x09C5 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n22.xml` | Tests CombiningChar with an illegal character. The character #x09C9 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n23.xml` | Tests CombiningChar with an illegal character. The character #x09CE occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n24.xml` | Tests CombiningChar with an illegal character. The character #x09D8 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n25.xml` | Tests CombiningChar with an illegal character. The character #x09E4 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n26.xml` | Tests CombiningChar with an illegal character. The character #x0A03 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n27.xml` | Tests CombiningChar with an illegal character. The character #x0A3D occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n28.xml` | Tests CombiningChar with an illegal character. The character #x0A46 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n29.xml` | Tests CombiningChar with an illegal character. The character #x0A49 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n30.xml` | Tests CombiningChar with an illegal character. The character #x0A4E occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n31.xml` | Tests CombiningChar with an illegal character. The character #x0A80 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n32.xml` | Tests CombiningChar with an illegal character. The character #x0A84 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n33.xml` | Tests CombiningChar with an illegal character. The character #x0ABB occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n34.xml` | Tests CombiningChar with an illegal character. The character #x0AC6 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n35.xml` | Tests CombiningChar with an illegal character. The character #x0ACA occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n36.xml` | Tests CombiningChar with an illegal character. The character #x0ACE occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n37.xml` | Tests CombiningChar with an illegal character. The character #x0B04 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n38.xml` | Tests CombiningChar with an illegal character. The character #x0B3B occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n39.xml` | Tests CombiningChar with an illegal character. The character #x0B44 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n40.xml` | Tests CombiningChar with an illegal character. The character #x0B4A occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n41.xml` | Tests CombiningChar with an illegal character. The character #x0B4E occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n42.xml` | Tests CombiningChar with an illegal character. The character #x0B58 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n43.xml` | Tests CombiningChar with an illegal character. The character #x0B84 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n44.xml` | Tests CombiningChar with an illegal character. The character #x0BC3 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n45.xml` | Tests CombiningChar with an illegal character. The character #x0BC9 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n46.xml` | Tests CombiningChar with an illegal character. The character #x0BD6 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n47.xml` | Tests CombiningChar with an illegal character. The character #x0C0D occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n48.xml` | Tests CombiningChar with an illegal character. The character #x0C45 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n49.xml` | Tests CombiningChar with an illegal character. The character #x0C49 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n50.xml` | Tests CombiningChar with an illegal character. The character #x0C54 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n51.xml` | Tests CombiningChar with an illegal character. The character #x0C81 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n52.xml` | Tests CombiningChar with an illegal character. The character #x0C84 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n53.xml` | Tests CombiningChar with an illegal character. The character #x0CC5 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n54.xml` | Tests CombiningChar with an illegal character. The character #x0CC9 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n55.xml` | Tests CombiningChar with an illegal character. The character #x0CD4 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n56.xml` | Tests CombiningChar with an illegal character. The character #x0CD7 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n57.xml` | Tests CombiningChar with an illegal character. The character #x0D04 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n58.xml` | Tests CombiningChar with an illegal character. The character #x0D45 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n59.xml` | Tests CombiningChar with an illegal character. The character #x0D49 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n60.xml` | Tests CombiningChar with an illegal character. The character #x0D4E occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n61.xml` | Tests CombiningChar with an illegal character. The character #x0D58 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n62.xml` | Tests CombiningChar with an illegal character. The character #x0E3F occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n63.xml` | Tests CombiningChar with an illegal character. The character #x0E3B occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n64.xml` | Tests CombiningChar with an illegal character. The character #x0E4F occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n66.xml` | Tests CombiningChar with an illegal character. The character #x0EBA occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n67.xml` | Tests CombiningChar with an illegal character. The character #x0EBE occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n68.xml` | Tests CombiningChar with an illegal character. The character #x0ECE occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n69.xml` | Tests CombiningChar with an illegal character. The character #x0F1A occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n70.xml` | Tests CombiningChar with an illegal character. The character #x0F36 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n71.xml` | Tests CombiningChar with an illegal character. The character #x0F38 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n72.xml` | Tests CombiningChar with an illegal character. The character #x0F3B occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n73.xml` | Tests CombiningChar with an illegal character. The character #x0F3A occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n74.xml` | Tests CombiningChar with an illegal character. The character #x0F70 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n75.xml` | Tests CombiningChar with an illegal character. The character #x0F85 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n76.xml` | Tests CombiningChar with an illegal character. The character #x0F8C occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n77.xml` | Tests CombiningChar with an illegal character. The character #x0F96 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n78.xml` | Tests CombiningChar with an illegal character. The character #x0F98 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n79.xml` | Tests CombiningChar with an illegal character. The character #x0FB0 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n80.xml` | Tests CombiningChar with an illegal character. The character #x0FB8 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n81.xml` | Tests CombiningChar with an illegal character. The character #x0FBA occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n82.xml` | Tests CombiningChar with an illegal character. The character #x20DD occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n83.xml` | Tests CombiningChar with an illegal character. The character #x20E2 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n84.xml` | Tests CombiningChar with an illegal character. The character #x3030 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P87-ibm87n85.xml` | Tests CombiningChar with an illegal character. The character #x309B occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P88-ibm88n03.xml` | Tests Digit with an illegal character. The character #x066A occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P88-ibm88n04.xml` | Tests Digit with an illegal character. The character #x06FA occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P88-ibm88n05.xml` | Tests Digit with an illegal character. The character #x0970 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P88-ibm88n06.xml` | Tests Digit with an illegal character. The character #x09F2 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P88-ibm88n08.xml` | Tests Digit with an illegal character. The character #x0AF0 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P88-ibm88n09.xml` | Tests Digit with an illegal character. The character #x0B70 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P88-ibm88n10.xml` | Tests Digit with an illegal character. The character #x0C65 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P88-ibm88n11.xml` | Tests Digit with an illegal character. The character #x0CE5 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P88-ibm88n12.xml` | Tests Digit with an illegal character. The character #x0CF0 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P88-ibm88n13.xml` | Tests Digit with an illegal character. The character #x0D70 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P88-ibm88n14.xml` | Tests Digit with an illegal character. The character #x0E5A occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P88-ibm88n15.xml` | Tests Digit with an illegal character. The character #x0EDA occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P88-ibm88n16.xml` | Tests Digit with an illegal character. The character #x0F2A occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P89-ibm89n03.xml` | Tests Extender with an illegal character. The character #x02D2 occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P89-ibm89n04.xml` | Tests Extender with an illegal character. The character #x03FE occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P89-ibm89n05.xml` | Tests Extender with an illegal character. The character #x065F occurs as the second character in the PITarget in the PI in the DTD. Expected an error message | `XML-E5` |
| `ibm-not-wf-P89-ibm89n06.xml` | Tests Extender with an illegal character. The character #x0EC7 occurs as the second character in the PITarget in the PI in the DTD. [Also contains two top-level elements -- one should be removed] Expected an error message | `XML-E5` |
| `ibm-not-wf-P89-ibm89n07.xml` | Tests Extender with an illegal character. The character #x3006 occurs as the second character in the PITarget in the PI in the DTD. [Also contains two top-level elements -- one should be removed] Expected an error message | `XML-E5` |
| `ibm-not-wf-P89-ibm89n08.xml` | Tests Extender with an illegal character. The character #x3030 occurs as the second character in the PITarget in the PI in the DTD. [Also contains two top-level elements -- one should be removed] Expected an error message | `XML-E5` |
| `ibm-not-wf-P89-ibm89n09.xml` | Tests Extender with an illegal character. The character #x3036 occurs as the second character in the PITarget in the PI in the DTD. [Also contains two top-level elements -- one should be removed] Expected an error message | `XML-E5` |
| `ibm-not-wf-P89-ibm89n10.xml` | Tests Extender with an illegal character. The character #x309C occurs as the second character in the PITarget in the PI in the DTD. [Also contains two top-level elements -- one should be removed] Expected an error message | `XML-E5` |
| `ibm-not-wf-P89-ibm89n11.xml` | Tests Extender with an illegal character. The character #x309F occurs as the second character in the PITarget in the PI in the DTD. [Also contains two top-level elements -- one should be removed] Expected an error message | `XML-E5` |
| `ibm-not-wf-P89-ibm89n12.xml` | Tests Extender with an illegal character. The character #x30FF occurs as the second character in the PITarget in the PI in the DTD. [Also contains two top-level elements -- one should be removed] Expected an error message | `XML-E5` |
| `ibm-1-1-valid-P46-ibm46i01.xml` | An element with Element-Only content contains the character #x85 (NEL not a whitespace character as defined by S). parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P46-ibm46i01.xml` | An element with Element-Only content contains the character #x85 (NEL not a whitespace character as defined by S). DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P46-ibm46i02.xml` | An element with Element-Only content contains the character #x2028 (LESP not a whitespace character as defined by S). parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P46-ibm46i02.xml` | An element with Element-Only content contains the character #x2028 (LESP not a whitespace character as defined by S). DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n01.xml` | This test contains embeded control character 0x1. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n02.xml` | This test contains embeded control character 0x2. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n03.xml` | This test contains embeded control character 0x3. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n04.xml` | This test contains embeded control character 0x4. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n05.xml` | This test contains embeded control character 0x5. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n06.xml` | This test contains embeded control character 0x6. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n07.xml` | This test contains embeded control character 0x7. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n08.xml` | This test contains embeded control character 0x8. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n09.xml` | This test contains embeded control character 0x0. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n10.xml` | This test contains embeded control character 0x100. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n11.xml` | This test contains embeded control character 0x0B. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n12.xml` | This test contains embeded control character 0x0C. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n14.xml` | This test contains embeded control character 0x0E. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n15.xml` | This test contains embeded control character 0x0F. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n16.xml` | This test contains embeded control character 0x10. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n17.xml` | This test contains embeded control character 0x11. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n18.xml` | This test contains embeded control character 0x12. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n19.xml` | This test contains embeded control character 0x13. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n20.xml` | This test contains embeded control character 0x14. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n21.xml` | This test contains embeded control character 0x15. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n22.xml` | This test contains embeded control character 0x16. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n23.xml` | This test contains embeded control character 0x17. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n24.xml` | This test contains embeded control character 0x18. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n25.xml` | This test contains embeded control character 0x19. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n26.xml` | This test contains embeded control character 0x1A. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n27.xml` | This test contains embeded control character 0x1B. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n28.xml` | This test contains embeded control character 0x1C. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n29.xml` | This test contains embeded control character 0x1D. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n30.xml` | This test contains embeded control character 0x1E. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n31.xml` | This test contains embeded control character 0x1F. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n32.xml` | This test contains embeded control character 0x7F. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n33.xml` | This test contains embeded control character 0x80. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n34.xml` | This test contains embeded control character 0x81. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n35.xml` | This test contains embeded control character 0x82. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n36.xml` | This test contains embeded control character 0x83. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n37.xml` | This test contains embeded control character 0x84. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n38.xml` | This test contains embeded control characters x82, x83 and x84. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n39.xml` | This test contains embeded control character 0x86. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n40.xml` | This test contains embeded control character 0x87. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n41.xml` | This test contains embeded control character 0x88. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n42.xml` | This test contains embeded control character 0x89. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n43.xml` | This test contains embeded control character 0x8A. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n44.xml` | This test contains embeded control character 0x8B. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n45.xml` | This test contains embeded control character 0x8C. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n46.xml` | This test contains embeded control character 0x8D. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n47.xml` | This test contains embeded control character 0x8E. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n48.xml` | This test contains embeded control character 0x8F. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n49.xml` | This test contains embeded control character 0x90. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n50.xml` | This test contains embeded control character 0x91. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n51.xml` | This test contains embeded control character 0x92. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n52.xml` | This test contains embeded control character 0x93. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n53.xml` | This test contains embeded control character 0x94. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n54.xml` | This test contains embeded control character 0x95. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n55.xml` | This test contains embeded control character 0x96. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n56.xml` | This test contains embeded control character 0x97. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n57.xml` | This test contains embeded control character 0x98. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n58.xml` | This test contains embeded control character 0x99. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n59.xml` | This test contains embeded control character 0x9A. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n60.xml` | This test contains embeded control character 0x9B. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n61.xml` | This test contains embeded control character 0x9C. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n62.xml` | This test contains embeded control character 0x9D. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n63.xml` | This test contains embeded control character 0x9E. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n64.xml` | This test contains embeded control characters present in an external entity. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n65.xml` | This test contains embeded control characters present in an external entity. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n66.xml` | This test contains embeded control characters present in an external entity. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n67.xml` | This test contains embeded character 0xD800. (Invalid UTF8 sequence) Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n68.xml` | This test contains embeded character 0xFFFE. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n69.xml` | This test contains embeded character 0xFFFF. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n70.xml` | This test contains a reference to character 0xFFFE. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P02-ibm02n71.xml` | This test contains a reference to character 0xFFFF. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n01.xml` | Tests an element with an illegal NameStartChar: #x300 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n02.xml` | Tests an element with an illegal NameStartChar: #0x333 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n03.xml` | Tests an element with an illegal NameStartChar: #0x369 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n04.xml` | Tests an element with an illegal NameStartChar: #0x37E Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n05.xml` | Tests an element with an illegal NameStartChar: #0x2000 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n06.xml` | Tests an element with an illegal NameStartChar: #0x2001 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n07.xml` | Tests an element with an illegal NameStartChar: #0x2002 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n08.xml` | Tests an element with an illegal NameStartChar: #0x2005 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n09.xml` | Tests an element with an illegal NameStartChar: #0x200B Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n10.xml` | Tests an element with an illegal NameStartChar: #0x200E Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n11.xml` | Tests an element with an illegal NameStartChar: #0x200F Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n12.xml` | Tests an element with an illegal NameStartChar: #0x2069 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n13.xml` | Tests an element with an illegal NameStartChar: #0x2190 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n14.xml` | Tests an element with an illegal NameStartChar: #0x23FF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n15.xml` | Tests an element with an illegal NameStartChar: #0x280F Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n16.xml` | Tests an element with an illegal NameStartChar: #0x2A00 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n17.xml` | Tests an element with an illegal NameStartChar: #0x2EDC Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n18.xml` | Tests an element with an illegal NameStartChar: #0x2B00 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n19.xml` | Tests an element with an illegal NameStartChar: #0x2BFF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n20.xml` | Tests an element with an illegal NameStartChar: #0x3000 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n21.xml` | Tests an element with an illegal NameStartChar: #0xD800 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n22.xml` | Tests an element with an illegal NameStartChar: #0xD801 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n23.xml` | Tests an element with an illegal NameStartChar: #0xDAFF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n24.xml` | Tests an element with an illegal NameStartChar: #0xDFFF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n25.xml` | Tests an element with an illegal NameStartChar: #0xEFFF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n26.xml` | Tests an element with an illegal NameStartChar: #0xF1FF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n27.xml` | Tests an element with an illegal NameStartChar: #0xF8FF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04-ibm04n28.xml` | Tests an element with an illegal NameStartChar: #0xFFFFF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an01.xml` | Tests an element with an illegal NameChar: #xB8 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an02.xml` | Tests an element with an illegal NameChar: #0xA1 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an03.xml` | Tests an element with an illegal NameChar: #0xAF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an04.xml` | Tests an element with an illegal NameChar: #0x37E Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an05.xml` | Tests an element with an illegal NameChar: #0x2000 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an06.xml` | Tests an element with an illegal NameChar: #0x2001 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an07.xml` | Tests an element with an illegal NameChar: #0x2002 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an08.xml` | Tests an element with an illegal NameChar: #0x2005 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an09.xml` | Tests an element with an illegal NameChar: #0x200B Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an10.xml` | Tests an element with an illegal NameChar: #0x200E Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an11.xml` | Tests an element with an illegal NameChar: #0x2038 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an12.xml` | Tests an element with an illegal NameChar: #0x2041 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an13.xml` | Tests an element with an illegal NameChar: #0x2190 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an14.xml` | Tests an element with an illegal NameChar: #0x23FF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an15.xml` | Tests an element with an illegal NameChar: #0x280F Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an16.xml` | Tests an element with an illegal NameChar: #0x2A00 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an17.xml` | Tests an element with an illegal NameChar: #0xFDD0 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an18.xml` | Tests an element with an illegal NameChar: #0xFDEF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an19.xml` | Tests an element with an illegal NameChar: #0x2FFF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an20.xml` | Tests an element with an illegal NameChar: #0x3000 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an21.xml` | Tests an element with an illegal NameChar: #0xD800 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an22.xml` | Tests an element with an illegal NameChar: #0xD801 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an23.xml` | Tests an element with an illegal NameChar: #0xDAFF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an24.xml` | Tests an element with an illegal NameChar: #0xDFFF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an25.xml` | Tests an element with an illegal NameChar: #0xEFFF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an26.xml` | Tests an element with an illegal NameChar: #0xF1FF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an27.xml` | Tests an element with an illegal NameChar: #0xF8FF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P04a-ibm04an28.xml` | Tests an element with an illegal NameChar: #0xFFFFF Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P05-ibm05n01.xml` | Tests an element with an illegal Name containing #0x0B Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P05-ibm05n02.xml` | Tests an element with an illegal Name containing #0x300 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P05-ibm05n03.xml` | Tests an element with an illegal Name containing #0x36F Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P05-ibm05n04.xml` | Tests an element with an illegal Name containing #0x203F Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P05-ibm05n05.xml` | Tests an element with an illegal Name containing #x2040 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P05-ibm05n06.xml` | Tests an element with an illegal Name containing #0xB7 Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n01.xml` | The VersionNum of the document entity is 1.1 and that of the external dtd 1.0. The external dtd contains the invalid XML1.1 but valid XML 1.0 character #x7F. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n02.xml` | The VersionNum of the document entity is 1.1 and that of the external dtd 1.0. The external dtd contains a comment with the invalid XML1.1 but valid XML 1.0 character #x80. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n03.xml` | The VersionNum of the document entity is 1.1 and that of the external dtd 1.0. The external dtd contains a PI with the invalid XML1.1 but valid XML 1.0 character #x9F. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n04.xml` | The VersionNum of the document entity is 1.1 and that of the external entity 1.0. The external entity the contains invalid XML1.1 but valid XML 1.0 character #x89. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n05.xml` | The VersionNum of the document entity is 1.1 and that of the external entity 1.0. The external entity contains the invalid XML1.1 but valid XML 1.0 character #x94. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n06.xml` | The VersionNum of the document entity is 1.1 and that of the external entity 1.0. The external entity contains the invalid XML1.1 but valid XML 1.0 character #x9F. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n07.xml` | The VersionNum of the document entity is 1.1 and the external dtd does not contain a textDecl. The external entity contains the invalid XML1.1 but valid XML 1.0 character #x7F. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n08.xml` | The VersionNum of the document entity is 1.1 and the external dtd does not contain a VersionNum in the textDecl. The external entity contains the invalid XML1.1 but valid XML 1.0 character #x9B. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n09.xml` | The VersionNum of the document entity is 1.1 and the external dtd does not contain a textDecl. The external entity contains the invalid XML1.1 but valid XML 1.0 character #x8D. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n10.xml` | The VersionNum of the document entity is 1.1 and the external dtd does not contain a VersionNum in the textDecl. The external entity contains the invalid XML 1.1 but valid XML 1.0 character #x84. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n11.xml` | The VersionNum of the document entity is 1.1 and the external dtd does not contain a textDecl. The external entity contains the invalid XML 1.1 but valid XML 1.0 character #x88. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n12.xml` | The VersionNum of the document entity is 1.1 and the external dtd does not contain a textDecl. The external entity contains the invalid XML 1.1 but valid XML 1.0 character #x8E. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n13.xml` | The VersionNum of the primary document entity is 1.0 and that of the external dtd is 1.0. The external dtd contains an external entity whose VersionNum is 1.1. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n14.xml` | The VersionNum of the primary document entity is 1.1 and that of the external dtd is 1.0. The external dtd contains an element declaration with an invalid XML 1.1 and 1.0 name. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n15.xml` | The VersionNum of the primary document entity is 1.1 and testDecl of the external dtd is absent. The external dtd contains an external entity whose VersionNum is 1.1 containing a valid XML1.0 but an invalid XML 1.1 character #x7F. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n16.xml` | The VersionNum of the primary document entity is 1.0 and VersioNum of the external entity is absent. The replacement text of the entity contains an element followed by the valid XML 1.1 of line character NEL #x85 in its empty elem tag. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n17.xml` | The VersionNum of the primary document entity is absent and that of the external entity is 1.0. The textDecl in the external entity contains an invalid XML1.0 but valid XML 1.1 enf of line character NEL #x85. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n18.xml` | The VersionNum of the primary document entity is absent and that of the external entity is 1.0. The textDecl in the external entity contains an invalid XML1.0 but valid XML 1.1 of line character Unicode line separator #x2028. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n19.xml` | The VersionNum of the primary document entity is 1.1 and that of the external dtd is absent. The external dtd contains an external entity whose VersionNum is absent and it contains a valid XML 1.0 but an invalid XML 1.1 character #x94. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n20.xml` | The VersionNum of the primary document entity is 1.1 and that of the external dtd is 1.1. The external dtd contains an external entity whose VersionNum is absent and it contains a valid XML 1.0 but an invalid XML 1.1 character #x8F. Expected an error message | `XML1-1` |
| `ibm-1-1-not-wf-P77-ibm77n21.xml` | The VersionNum of the primary document entity is 1.1 and the texlDecl of the external dtd is absent. The external dtd contains a reference to an external parameter entity whose VersionNum is absent from the textDecl and it contains an invalid XML 1.1 character #x8F. Expected an error message | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v01.xml` | This test case covers legal character ranges plus discrete legal characters for production 02 of the XML1.1 sepcification. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v01.xml` | This test case covers legal character ranges plus discrete legal characters for production 02 of the XML1.1 sepcification. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v01.xml` | This test case covers legal character ranges plus discrete legal characters for production 02 of the XML1.1 sepcification. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v02.xml` | This test case covers control characters x1 to x1F and x7F to x9F which should only appear as character references. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v02.xml` | This test case covers control characters x1 to x1F and x7F to x9F which should only appear as character references. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v02.xml` | This test case covers control characters x1 to x1F and x7F to x9F which should only appear as character references. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v03.xml` | This test case covers control characters x1 to x1F and x7F to x9F which appear as character references as an entity's replacement text. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v03.xml` | This test case covers control characters x1 to x1F and x7F to x9F which appear as character references as an entity's replacement text. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v03.xml` | This test case covers control characters x1 to x1F and x7F to x9F which appear as character references as an entity's replacement text. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v04.xml` | This test case contains embeded whitespace characters some form the range 1 - 1F. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v04.xml` | This test case contains embeded whitespace characters some form the range 1 - 1F. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v04.xml` | This test case contains embeded whitespace characters some form the range 1 - 1F. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v05.xml` | This test case contains valid char references that match the char production. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v05.xml` | This test case contains valid char references that match the char production. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v05.xml` | This test case contains valid char references that match the char production. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v06.xml` | This test case contains valid char references in the CDATA section, comment and processing instruction of an external entity that match the char production. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v06.xml` | This test case contains valid char references in the CDATA section, comment and processing instruction of an external entity that match the char production. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P02-ibm02v06.xml` | This test case contains valid char references in the CDATA section, comment and processing instruction of an external entity that match the char production. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v01.xml` | The two character sequence #x0D #x85 in an external entity must be normalized to a single newline. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v01.xml` | The two character sequence #x0D #x85 in an external entity must be normalized to a single newline. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v01.xml` | The two character sequence #x0D #x85 in an external entity must be normalized to a single newline. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v02.xml` | The single character sequence #x85 in an external entity must be normalized to a single newline. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v02.xml` | The single character sequence #x85 in an external entity must be normalized to a single newline. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v02.xml` | The single character sequence #x85 in an external entity must be normalized to a single newline. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v03.xml` | The two character sequence #x0D #x85 in an external entity must be normalized to a single newline. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v03.xml` | The two character sequence #x0D #x85 in an external entity must be normalized to a single newline. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v03.xml` | The two character sequence #x0D #x85 in an external entity must be normalized to a single newline. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v04.xml` | The single character sequence #x85 in an external entity must be normalized to a single newline. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v04.xml` | The single character sequence #x85 in an external entity must be normalized to a single newline. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v04.xml` | The single character sequence #x85 in an external entity must be normalized to a single newline. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v05.xml` | The two character sequence #x0D #x85 in a document entity must be normalized to a single newline. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v05.xml` | The two character sequence #x0D #x85 in a document entity must be normalized to a single newline. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v05.xml` | The two character sequence #x0D #x85 in a document entity must be normalized to a single newline. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v06.xml` | The single character sequence #x85 in a document entity must be normalized to a single newline. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v06.xml` | The single character sequence #x85 in a document entity must be normalized to a single newline. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v06.xml` | The single character sequence #x85 in a document entity must be normalized to a single newline. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v07.xml` | The single character sequence #x2028 in a document entity must be normalized to a single newline. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v07.xml` | The single character sequence #x2028 in a document entity must be normalized to a single newline. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v07.xml` | The single character sequence #x2028 in a document entity must be normalized to a single newline. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v08.xml` | The single character sequence #x85 in the XMLDecl must be normalized to a single newline. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v08.xml` | The single character sequence #x85 in the XMLDecl must be normalized to a single newline. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v08.xml` | The single character sequence #x85 in the XMLDecl must be normalized to a single newline. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v09.xml` | The single character sequence #x2028 in the XMLDecl must be normalized to a single newline. (This test is questionable) parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v09.xml` | The single character sequence #x2028 in the XMLDecl must be normalized to a single newline. (This test is questionable) parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P03-ibm03v09.xml` | The single character sequence #x2028 in the XMLDecl must be normalized to a single newline. (This test is questionable) DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P04-ibm04av01.xml` | This test case covers legal NameChars character ranges plus discrete legal characters for production 04a. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P04-ibm04av01.xml` | This test case covers legal NameChars character ranges plus discrete legal characters for production 04a. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P04-ibm04av01.xml` | This test case covers legal NameChars character ranges plus discrete legal characters for production 04a. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P05-ibm05v04.xml` | This test case covers legal ID/IDREF (Names) as per production 5. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P05-ibm05v04.xml` | This test case covers legal ID/IDREF (Names) as per production 5. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P05-ibm05v04.xml` | This test case covers legal ID/IDREF (Names) as per production 5. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P047-ibm07v01.xml` | This test case covers legal NMTOKEN Name character ranges plus discrete legal characters for production 7. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P047-ibm07v01.xml` | This test case covers legal NMTOKEN Name character ranges plus discrete legal characters for production 7. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P047-ibm07v01.xml` | This test case covers legal NMTOKEN Name character ranges plus discrete legal characters for production 7. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v01.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external DTD is 1.0. The character #xC0 which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v01.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external DTD is 1.0. The character #xC0 which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v01.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external DTD is 1.0. The character #xC0 which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v02.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external DTD is 1.0. The character #x1FFF which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v02.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external DTD is 1.0. The character #x1FFF which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v02.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external DTD is 1.0. The character #x1FFF which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v03.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external DTD is 1.0. The character #xF901 which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v03.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external DTD is 1.0. The character #xF901 which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v03.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external DTD is 1.0. The character #xF901 which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v04.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external entity is 1.0. The character #xD6 which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v04.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external entity is 1.0. The character #xD6 which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v04.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external entity is 1.0. The character #xD6 which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v05.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external entity is 1.0. The character #x1FFF which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v05.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external entity is 1.0. The character #x1FFF which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v05.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external entity is 1.0. The character #x1FFF which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v06.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external entity is 1.0. The character #xF901 which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v06.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external entity is 1.0. The character #xF901 which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v06.xml` | The VersionNum of the document entity is 1.1 whereas the VersionNum of the external entity is 1.0. The character #xF901 which is a valid XML 1.1 but an invalid XML 1.0 character is present in both documents. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v07.xml` | The VersionNum of the document and external dtd is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #xD8. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v07.xml` | The VersionNum of the document and external dtd is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #xD8. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v07.xml` | The VersionNum of the document and external dtd is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #xD8. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v08.xml` | The VersionNum of the document and external dtd is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #x1FFF. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v08.xml` | The VersionNum of the document and external dtd is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #x1FFF. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v08.xml` | The VersionNum of the document and external dtd is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #x1FFF. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v09.xml` | The VersionNum of the document and external dtd is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #xF901. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v09.xml` | The VersionNum of the document and external dtd is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #xF901. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v09.xml` | The VersionNum of the document and external dtd is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #xF901. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v10.xml` | The VersionNum of the document and external entity is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #xF6. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v10.xml` | The VersionNum of the document and external entity is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #xF6. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v10.xml` | The VersionNum of the document and external entity is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #xF6. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v11.xml` | The VersionNum of the document and external entity is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #x1FFF. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v11.xml` | The VersionNum of the document and external entity is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #x1FFF. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v11.xml` | The VersionNum of the document and external entity is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #x1FFF. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v12.xml` | The VersionNum of the document and external entity is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #xF901. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v12.xml` | The VersionNum of the document and external entity is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #xF901. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v12.xml` | The VersionNum of the document and external entity is 1.1 and both contain the valid XML1.1 but invalid XML1.0 character #xF901. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v13.xml` | The VersionNum of the document entity is 1.1 but the external dtd does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #xF8. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v13.xml` | The VersionNum of the document entity is 1.1 but the external dtd does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #xF8. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v13.xml` | The VersionNum of the document entity is 1.1 but the external dtd does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #xF8. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v14.xml` | The VersionNum of the document entity is 1.1 but the external dtd does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #x1FFF. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v14.xml` | The VersionNum of the document entity is 1.1 but the external dtd does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #x1FFF. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v14.xml` | The VersionNum of the document entity is 1.1 but the external dtd does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #x1FFF. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v15.xml` | The VersionNum of the document entity is 1.1 but the external dtd does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #xF901. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v15.xml` | The VersionNum of the document entity is 1.1 but the external dtd does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #xF901. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v15.xml` | The VersionNum of the document entity is 1.1 but the external dtd does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #xF901. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v16.xml` | The VersionNum of the document entity is 1.1 but the external entity does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #x2FF. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v16.xml` | The VersionNum of the document entity is 1.1 but the external entity does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #x2FF. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v16.xml` | The VersionNum of the document entity is 1.1 but the external entity does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #x2FF. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v17.xml` | The VersionNum of the document entity is 1.1 but the external entity does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #x1FFF. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v17.xml` | The VersionNum of the document entity is 1.1 but the external entity does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #x1FFF. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v17.xml` | The VersionNum of the document entity is 1.1 but the external entity does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #x1FFF. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v18.xml` | The VersionNum of the document entity is 1.1 but the external entity does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #xF901. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v18.xml` | The VersionNum of the document entity is 1.1 but the external entity does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #xF901. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v18.xml` | The VersionNum of the document entity is 1.1 but the external entity does not contain a textDecl and both contain the valid XML1.1 but invalid XML1.0 character #xF901. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v19.xml` | The VersionNum of the document and external dtd is 1.1. The replacement text of an entity declared in the external DTD contains a reference to the character #x7F. This entity is not referenced in the document entity. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v19.xml` | The VersionNum of the document and external dtd is 1.1. The replacement text of an entity declared in the external DTD contains a reference to the character #x7F. This entity is not referenced in the document entity. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v19.xml` | The VersionNum of the document and external dtd is 1.1. The replacement text of an entity declared in the external DTD contains a reference to the character #x7F. This entity is not referenced in the document entity. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v20.xml` | The VersionNum of the document and external dtd is 1.1. The replacement text of an entity declared in the external DTD contains a reference to the character #x80. This entity is not referenced in the document entity. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v20.xml` | The VersionNum of the document and external dtd is 1.1. The replacement text of an entity declared in the external DTD contains a reference to the character #x80. This entity is not referenced in the document entity. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v20.xml` | The VersionNum of the document and external dtd is 1.1. The replacement text of an entity declared in the external DTD contains a reference to the character #x80. This entity is not referenced in the document entity. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v21.xml` | The VersionNum of the document and external dtd is 1.1. The replacement text of an entity declared in the external DTD contains a reference to the character #x9F. This entity is not referenced in the document entity. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v21.xml` | The VersionNum of the document and external dtd is 1.1. The replacement text of an entity declared in the external DTD contains a reference to the character #x9F. This entity is not referenced in the document entity. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v21.xml` | The VersionNum of the document and external dtd is 1.1. The replacement text of an entity declared in the external DTD contains a reference to the character #x9F. This entity is not referenced in the document entity. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v22.xml` | The VersionNum of the document and the external entity is 1.1. The entity contains a reference to the character #x7F. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v22.xml` | The VersionNum of the document and the external entity is 1.1. The entity contains a reference to the character #x7F. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v22.xml` | The VersionNum of the document and the external entity is 1.1. The entity contains a reference to the character #x7F. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v23.xml` | The VersionNum of the document and the external entity is 1.1. The entity contains a reference to the character #x80. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v23.xml` | The VersionNum of the document and the external entity is 1.1. The entity contains a reference to the character #x80. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v23.xml` | The VersionNum of the document and the external entity is 1.1. The entity contains a reference to the character #x80. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v24.xml` | The VersionNum of the document and the external entity is 1.1. The entity contains a reference to the character #x9F. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v24.xml` | The VersionNum of the document and the external entity is 1.1. The entity contains a reference to the character #x9F. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v24.xml` | The VersionNum of the document and the external entity is 1.1. The entity contains a reference to the character #x9F. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v25.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external DTD. The replacement text of an entity declared in the external DTD contains a reference to the character #x7F, #x8F. This entity is not referenced in the document entity. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v25.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external DTD. The replacement text of an entity declared in the external DTD contains a reference to the character #x7F, #x8F. This entity is not referenced in the document entity. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v25.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external DTD. The replacement text of an entity declared in the external DTD contains a reference to the character #x7F, #x8F. This entity is not referenced in the document entity. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v26.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external DTD. The replacement text of an entity declared in the external DTD contains a reference to the character #x80, #x90. This entity is not referenced in the document entity. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v26.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external DTD. The replacement text of an entity declared in the external DTD contains a reference to the character #x80, #x90. This entity is not referenced in the document entity. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v26.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external DTD. The replacement text of an entity declared in the external DTD contains a reference to the character #x80, #x90. This entity is not referenced in the document entity. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v27.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external DTD. The replacement text of an entity declared in the external DTD contains a reference to the character #x81, #x9F. This entity is not referenced in the document entity. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v27.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external DTD. The replacement text of an entity declared in the external DTD contains a reference to the character #x81, #x9F. This entity is not referenced in the document entity. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v27.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external DTD. The replacement text of an entity declared in the external DTD contains a reference to the character #x81, #x9F. This entity is not referenced in the document entity. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v28.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external entity. The replacement text of an entity declared in the external DTD contains a reference to the character #x7F, #x80, #x9F. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v28.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external entity. The replacement text of an entity declared in the external DTD contains a reference to the character #x7F, #x80, #x9F. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v28.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external entity. The replacement text of an entity declared in the external DTD contains a reference to the character #x7F, #x80, #x9F. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v29.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external entity. The replacement text of an entity declared in the external DTD contains a reference to the character #x85, #x8F. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v29.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external entity. The replacement text of an entity declared in the external DTD contains a reference to the character #x85, #x8F. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v29.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external entity. The replacement text of an entity declared in the external DTD contains a reference to the character #x85, #x8F. DOM comparision XMLML as XDM | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v30.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external entity. The replacement text of an entity declared in the external DTD contains a reference to the character #x1, #x7F. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v30.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external entity. The replacement text of an entity declared in the external DTD contains a reference to the character #x1, #x7F. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `ibm-1-1-valid-P77-ibm77v30.xml` | The VersionNum of the document is 1.1 and the textDecl is missing in the external entity. The replacement text of an entity declared in the external DTD contains a reference to the character #x1, #x7F. DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-e2e-14` | Declarations mis-nested wrt parameter entities are just validity errors (but note that some parsers treat some such errors as fatal) parsing and serialize No change after parsed and serialized | `PE_1` |
| `rmt-e2e-14` | Declarations mis-nested wrt parameter entities are just validity errors (but note that some parsers treat some such errors as fatal) DOM comparision XMLML as XDM | `PE_1` |
| `rmt-e2e-50` | All line-ends are normalized, even those not passed to the application. NB this can only be tested effectively in XML 1.1, since CR is in the S production; in 1.1 we can use NEL which isn't. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-e2e-50` | All line-ends are normalized, even those not passed to the application. NB this can only be tested effectively in XML 1.1, since CR is in the S production; in 1.1 we can use NEL which isn't. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-e2e-50` | All line-ends are normalized, even those not passed to the application. NB this can only be tested effectively in XML 1.1, since CR is in the S production; in 1.1 we can use NEL which isn't. DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-001` | External subset has later version number Expected an error message | `XML1-1` |
| `rmt-002` | External PE has later version number Expected an error message | `XML1-1` |
| `rmt-003` | External general entity has later version number Expected an error message | `XML1-1` |
| `rmt-004` | External general entity has later version number (no decl means 1.0) Expected an error message | `XML1-1` |
| `rmt-005` | Indirect external general entity has later version number Expected an error message | `XML1-1` |
| `rmt-006` | Second-level external general entity has later version number than first-level, but not later than document, so not an error. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-006` | Second-level external general entity has later version number than first-level, but not later than document, so not an error. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-006` | Second-level external general entity has later version number than first-level, but not later than document, so not an error. DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-007` | A vanilla XML 1.1 document parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-007` | A vanilla XML 1.1 document parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-007` | A vanilla XML 1.1 document DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-008` | an implausibly-versioned document Parser returns anything | `XML1-1` |
| `rmt-009` | External general entity has implausible version number Parser returns anything | `XML1-1` |
| `rmt-010` | Contains a C1 control, legal in XML 1.0, illegal in XML 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-010` | Contains a C1 control, legal in XML 1.0, illegal in XML 1.1 parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-010` | Contains a C1 control, legal in XML 1.0, illegal in XML 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-011` | Contains a C1 control, legal in XML 1.0, illegal in XML 1.1 Expected an error message | `XML1-1` |
| `rmt-012` | Contains a DEL, legal in XML 1.0, illegal in XML 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-012` | Contains a DEL, legal in XML 1.0, illegal in XML 1.1 parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-012` | Contains a DEL, legal in XML 1.0, illegal in XML 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-013` | Contains a DEL, legal in XML 1.0, illegal in XML 1.1 Expected an error message | `XML1-1` |
| `rmt-014` | Has a "long s" in a name, legal in XML 1.1, illegal in XML 1.0 thru 4th edition Expected an error message | `XML-E5` |
| `rmt-015` | Has a "long s" in a name, legal in XML 1.1, illegal in XML 1.0 thru 4th edition parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-015` | Has a "long s" in a name, legal in XML 1.1, illegal in XML 1.0 thru 4th edition DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-016` | Has a Byzantine Musical Symbol Kratimata in a name, legal in XML 1.1, illegal in XML 1.0 thru 4th edition Expected an error message | `XML-E5` |
| `rmt-017` | Has a Byzantine Musical Symbol Kratimata in a name, legal in XML 1.1, illegal in XML 1.0 thru 4th edition parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-017` | Has a Byzantine Musical Symbol Kratimata in a name, legal in XML 1.1, illegal in XML 1.0 thru 4th edition DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-018` | Has the last legal namechar in XML 1.1, illegal in XML 1.0 thru 4th edition parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-018` | Has the last legal namechar in XML 1.1, illegal in XML 1.0 thru 4th edition DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-019` | Has the last legal namechar in XML 1.1, illegal in XML 1.0 thru 4th edition Expected an error message | `XML-E5` |
| `rmt-020` | Has the first character after the last legal namechar in XML 1.1, illegal in both XML 1.0 and 1.1 Expected an error message | `XML1-1` |
| `rmt-021` | Has the first character after the last legal namechar in XML 1.1, illegal in both XML 1.0 and 1.1 Expected an error message | `XML1-1` |
| `rmt-022` | Has a NEL character; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-022` | Has a NEL character; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-022` | Has a NEL character; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-023` | Has a NEL character; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-023` | Has a NEL character; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-023` | Has a NEL character; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-024` | Has an LSEP character; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-024` | Has an LSEP character; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-024` | Has an LSEP character; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-025` | Has an LSEP character; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-025` | Has an LSEP character; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-025` | Has an LSEP character; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-026` | Has CR-NEL; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-026` | Has CR-NEL; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-026` | Has CR-NEL; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-027` | Has CR-NEL; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-027` | Has CR-NEL; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-027` | Has CR-NEL; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-028` | Has CR-LSEP; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1. Note that CR and LSEP are not combined into a single LF parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-028` | Has CR-LSEP; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1. Note that CR and LSEP are not combined into a single LF parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-028` | Has CR-LSEP; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1. Note that CR and LSEP are not combined into a single LF DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-029` | Has CR-LSEP; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-029` | Has CR-LSEP; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-029` | Has CR-LSEP; legal in both XML 1.0 and 1.1, but different canonical output because of normalization in 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-030` | Has a NEL character in an NMTOKENS attribute; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-030` | Has a NEL character in an NMTOKENS attribute; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-031` | Has a NEL character in an NMTOKENS attribute; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-031` | Has a NEL character in an NMTOKENS attribute; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-031` | Has a NEL character in an NMTOKENS attribute; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-032` | Has an LSEP character in an NMTOKENS attribute; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-032` | Has an LSEP character in an NMTOKENS attribute; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-033` | Has an LSEP character in an NMTOKENS attribute; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-033` | Has an LSEP character in an NMTOKENS attribute; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-033` | Has an LSEP character in an NMTOKENS attribute; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-034` | Has an NMTOKENS attribute containing a CR character that comes from a character reference in an internal entity. Because CR is in the S production, this is valid in both XML 1.0 and 1.1. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-034` | Has an NMTOKENS attribute containing a CR character that comes from a character reference in an internal entity. Because CR is in the S production, this is valid in both XML 1.0 and 1.1. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-034` | Has an NMTOKENS attribute containing a CR character that comes from a character reference in an internal entity. Because CR is in the S production, this is valid in both XML 1.0 and 1.1. DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-035` | Has an NMTOKENS attribute containing a CR character that comes from a character reference in an internal entity. Because CR is in the S production, this is valid in both XML 1.0 and 1.1. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-035` | Has an NMTOKENS attribute containing a CR character that comes from a character reference in an internal entity. Because CR is in the S production, this is valid in both XML 1.0 and 1.1. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-035` | Has an NMTOKENS attribute containing a CR character that comes from a character reference in an internal entity. Because CR is in the S production, this is valid in both XML 1.0 and 1.1. DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-036` | Has an NMTOKENS attribute containing a NEL character that comes from a character reference in an internal entity. Because NEL is not in the S production (even though real NELs are converted to LF on input), this is invalid in both XML 1.0 and 1.1. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-036` | Has an NMTOKENS attribute containing a NEL character that comes from a character reference in an internal entity. Because NEL is not in the S production (even though real NELs are converted to LF on input), this is invalid in both XML 1.0 and 1.1. DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-037` | Has an NMTOKENS attribute containing a NEL character that comes from a character reference in an internal entity. Because NEL is not in the S production (even though real NELs are converted to LF on input), this is invalid in both XML 1.0 and 1.1. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-037` | Has an NMTOKENS attribute containing a NEL character that comes from a character reference in an internal entity. Because NEL is not in the S production (even though real NELs are converted to LF on input), this is invalid in both XML 1.0 and 1.1. DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-038` | Contains a C0 control character (form-feed), illegal in both XML 1.0 and 1.1 Expected an error message | `XML1-1` |
| `rmt-039` | Contains a C0 control character (form-feed), illegal in both XML 1.0 and 1.1 Expected an error message | `XML1-1` |
| `rmt-040` | Contains a C1 control character (partial line up), legal in XML 1.0 but not 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-040` | Contains a C1 control character (partial line up), legal in XML 1.0 but not 1.1 parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-040` | Contains a C1 control character (partial line up), legal in XML 1.0 but not 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-041` | Contains a C1 control character (partial line up), legal in XML 1.0 but not 1.1 Expected an error message | `XML1-1` |
| `rmt-042` | Contains a character reference to a C0 control character (form-feed), legal in XML 1.1 but not 1.0 Expected an error message | `XML1-1` |
| `rmt-043` | Contains a character reference to a C0 control character (form-feed), legal in XML 1.1 but not 1.0 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-043` | Contains a character reference to a C0 control character (form-feed), legal in XML 1.1 but not 1.0 parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-043` | Contains a character reference to a C0 control character (form-feed), legal in XML 1.1 but not 1.0 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-044` | Contains a character reference to a C1 control character (partial line up), legal in both XML 1.0 and 1.1 (but for different reasons) parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-044` | Contains a character reference to a C1 control character (partial line up), legal in both XML 1.0 and 1.1 (but for different reasons) parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-044` | Contains a character reference to a C1 control character (partial line up), legal in both XML 1.0 and 1.1 (but for different reasons) DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-045` | Contains a character reference to a C1 control character (partial line up), legal in both XML 1.0 and 1.1 (but for different reasons) parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-045` | Contains a character reference to a C1 control character (partial line up), legal in both XML 1.0 and 1.1 (but for different reasons) parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-045` | Contains a character reference to a C1 control character (partial line up), legal in both XML 1.0 and 1.1 (but for different reasons) DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-046` | Has a NEL character in element content whitespace; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-046` | Has a NEL character in element content whitespace; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-047` | Has a NEL character in element content whitespace; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-047` | Has a NEL character in element content whitespace; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-047` | Has a NEL character in element content whitespace; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-048` | Has an LSEP character in element content whitespace; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-048` | Has an LSEP character in element content whitespace; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-049` | has an LSEP character in element content whitespace; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-049` | has an LSEP character in element content whitespace; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-049` | has an LSEP character in element content whitespace; well-formed in both XML 1.0 and 1.1, but valid only in 1.1 DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-050` | Has element content whitespace containing a CR character that comes from a character reference in an internal entity. Because CR is in the S production, this is valid in both XML 1.0 and 1.1. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-050` | Has element content whitespace containing a CR character that comes from a character reference in an internal entity. Because CR is in the S production, this is valid in both XML 1.0 and 1.1. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-050` | Has element content whitespace containing a CR character that comes from a character reference in an internal entity. Because CR is in the S production, this is valid in both XML 1.0 and 1.1. DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-051` | Has element content whitespace containing a CR character that comes from a character reference in an internal entity. Because CR is in the S production, this is valid in both XML 1.0 and 1.1. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-051` | Has element content whitespace containing a CR character that comes from a character reference in an internal entity. Because CR is in the S production, this is valid in both XML 1.0 and 1.1. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-051` | Has element content whitespace containing a CR character that comes from a character reference in an internal entity. Because CR is in the S production, this is valid in both XML 1.0 and 1.1. DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-052` | Has element content whitespace containing a NEL character that comes from a character reference in an internal entity. Because NEL is not in the S production (even though real NELs are converted to LF on input), this is invalid in both XML 1.0 and 1.1. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-052` | Has element content whitespace containing a NEL character that comes from a character reference in an internal entity. Because NEL is not in the S production (even though real NELs are converted to LF on input), this is invalid in both XML 1.0 and 1.1. DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-053` | Has element content whitespace containing a NEL character that comes from a character reference in an internal entity. Because NEL is not in the S production (even though real NELs are converted to LF on input), this is invalid in both XML 1.0 and 1.1. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-053` | Has element content whitespace containing a NEL character that comes from a character reference in an internal entity. Because NEL is not in the S production (even though real NELs are converted to LF on input), this is invalid in both XML 1.0 and 1.1. DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-054` | Contains a character reference to a C0 control character (form-feed) in an entity value. This will be legal (in XML 1.1) when the entity declaration is parsed, but what about when it is used? According to the grammar in the CR spec, it should be illegal (because the replacement text must match "content"), but this is probably not intended. This will be fixed in the PR version. parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-054` | Contains a character reference to a C0 control character (form-feed) in an entity value. This will be legal (in XML 1.1) when the entity declaration is parsed, but what about when it is used? According to the grammar in the CR spec, it should be illegal (because the replacement text must match "content"), but this is probably not intended. This will be fixed in the PR version. parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-054` | Contains a character reference to a C0 control character (form-feed) in an entity value. This will be legal (in XML 1.1) when the entity declaration is parsed, but what about when it is used? According to the grammar in the CR spec, it should be illegal (because the replacement text must match "content"), but this is probably not intended. This will be fixed in the PR version. DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-055` | Has a Latin-1 NEL in the XML declaration (to be made an error in PR) Parser returns anything | `XML1-1` |
| `rmt-056` | Has a UTF-8 NEL in the XML declaration (to be made an error in PR) Parser returns anything | `XML1-1` |
| `rmt-057` | Has a UTF-8 LSEP in the XML declaration (to be made an error in PR) Parser returns anything | `XML1-1` |
| `rmt-ns11-001` | Namespace name test: a perfectly good http IRI that is not a URI parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-ns11-001` | Namespace name test: a perfectly good http IRI that is not a URI parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-ns11-001` | Namespace name test: a perfectly good http IRI that is not a URI DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-ns11-002` | Namespace inequality test: different escaping of non-ascii letter parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-ns11-002` | Namespace inequality test: different escaping of non-ascii letter parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-ns11-002` | Namespace inequality test: different escaping of non-ascii letter DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-ns11-003` | 1.1 style prefix unbinding parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-ns11-003` | 1.1 style prefix unbinding parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-ns11-003` | 1.1 style prefix unbinding DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-ns11-004` | 1.1 style prefix unbinding and rebinding parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-ns11-004` | 1.1 style prefix unbinding and rebinding parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-ns11-004` | 1.1 style prefix unbinding and rebinding DOM comparision XMLML as XDM | `XML1-1` |
| `rmt-ns11-005` | Illegal use of prefix that has been unbound Expected an error message | `XML1-1` |
| `rmt-ns11-006` | Test whether non-Latin-1 characters are accepted in IRIs, and whether they are correctly distinguished parsing and serialize No change after parsed and serialized | `XML1-1` |
| `rmt-ns11-006` | Test whether non-Latin-1 characters are accepted in IRIs, and whether they are correctly distinguished parsing the DTD and validate it Parsed DTD is valid | `XML1-1` |
| `rmt-ns11-006` | Test whether non-Latin-1 characters are accepted in IRIs, and whether they are correctly distinguished DOM comparision XMLML as XDM | `XML1-1` |
| `ht-bh-ns11-007` | Attempt to unbind xmlns 'namespace' Expected an error message | `XML1-1` |
| `ht-bh-ns11-008` | Attempt to unbind xml namespace Expected an error message | `XML1-1` |
| `rmt-e3e-13` | Even internal parameter entity references are enough to make undeclared entities into mere validity errors rather than well-formedness errors. parsing and serialize No change after parsed and serialized | `SA_2` |
| `invalid-bo-4` | Two byte order marks in general entity produce only one (big-endian) parsing and serialize No change after parsed and serialized | `BIN_1` |
| `invalid-bo-4` | Two byte order marks in general entity produce only one (big-endian) DOM comparision XMLML as XDM | `BIN_1` |
| `x-rmt-008` | a document with version=1.7, illegal in XML 1.0 through 4th edition Parser returns anything | `XML-E5` |
| `x-rmt5-016` | Has a Byzantine Musical Symbol Kratimata in a name, legal in XML 1.1, legal in XML 1.0 5th edition parsing and serialize No change after parsed and serialized | `BIN_2` |
| `x-rmt5-019` | Has the last legal namechar in XML 1.1, legal in XML 1.0 5th edition parsing and serialize No change after parsed and serialized | `BIN_2` |
| `hst-lhs-007` | UTF-8 BOM plus xml decl of iso-8859-1 incompatible Expected an error message | `BIN_1` |
| `hst-lhs-008` | UTF-16 BOM plus xml decl of utf-8 (using UTF-16 coding) incompatible Expected an error message | `BIN_1` |

