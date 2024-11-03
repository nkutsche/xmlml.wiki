**Important:** this function is in a [separate XSLT package](./Integration#usage-of-xpath-module). 

## Function API of the X(ML)² XPath Module

The following functions are provided by the XSLT Package of the X(ML)² XPath Module:

```xquery

mlmlp:xpath-evaluate($context as item()?, $xpath as xs:string) as item()*
mlmlp:xpath-evaluate($context as item()?, $xpath as xs:string, $execution-context as map(*)) as item()*
```

The following namespaces binding was used:


| Prefix | Namespace URI |
|---|---|
| `mlmlp` | `http://www.nkutsche.com/xmlml/xpath` |
| `xs` | `http://www.w3.org/2001/XMLSchema` |

### Function `mlmlp:xpath-evaluate`

The function get's an XPath expression (`$xpath`) and evaluates it in the context of an item (`$context`) or an empty sequence. The return value is the evaluation result. The `$execution-context` is passed through the underline `xpe:xpath-evaluate` function (see [XPath evaluation in the XPath model project](https://github.com/nkutsche/xpath-model/wiki/API#xpath-evaluation-functions)). The description of the expected map and the functionality of its entries can be found in the [XPath model documentation](https://github.com/nkutsche/xpath-model/wiki/XPath-Evaluation#execution-context).


## XPath Evaluation for XNodes

The special feature of the XPath evaluation in the X(ml)² XPath module is that nodes are represented in any case as XNodes (see [General Concepts](./Structure-Details-and-More-Samples#general-concepts)). That means that a node context has to be provided as XNode and if the evaluation result is a node it will returned as XNode. The same applies to all provided variable values.

To achive that the evaluation in the context of an XNode is XPath conform the [XPath evaluation rules of XNodes](./Structure-Details-and-More-Samples#xpath-evaluation-rules-of-xnodes) are applied.  