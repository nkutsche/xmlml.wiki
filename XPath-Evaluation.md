**Important:** this function is in a [separate XSLT package](./Integration#usage-of-xpath-module). 

## Function API of the X(ML)² XPath Module

The following functions are provided by the XSLT Package of the X(ML)² XPath Module:

```xquery

mlmlp:xpath-evaluate($context as item()?, $xpath as xs:string) as item()*
mlmlp:xpath-evaluate($context as item()?, $xpath as xs:string, $static-context as map(*)) as item()*
```

The following namespaces binding was used:


| Prefix | Namespace URI |
|---|---|
| `mlmlp` | `http://www.nkutsche.com/xmlml/xpath` |
| `xs` | `http://www.w3.org/2001/XMLSchema` |

### Function `mlmlp:xpath-evaluate`

The function get's an XPath expression (`$xpath`) and evaluates it in the context of an item (`$context`) or an empty sequence. The return value is the evaluation result.


## XPath Evaluation for XNodes

The special feature of the XPath evaluation in the X(ml)² XPath module is that nodes are represented in any case as XNodes (see [General Concepts](./Structure-Details-and-More-Samples#general-concepts)). That means that a node context has to be provided as XNode and if the evaluation result is a node it will returned as XNode. The same applies to all provided variable values.

To achive that the evaluation in the convext of an XNode is XPath conform the following rules are applied. 

### Navigation on XNodes

The navigation between XNodes with location steps requires the adaption of the meaning of XPath axes:

* An XNode is on the `parent` axis of all *Sub XNodes*.
* *Attribute Sub XNodes* of XNode `XN` can be selected only by the `attribute` axis starting from `XN`.
* *Namespace Sub XNodes* of XNode `XN` can be selected only by the `namespace` axis starting from `XN`.
* *Child Sub XNodes* of XNode `XN`
    * are on the `child` axis of `XN`
    * are siblings in that order as they occur in the X(ml)² tree 
    
Any other axis can be derived from that adapted axes (e.g. `ancestor` are the revursive usage of the `parent` axis).
    
### Node type of XNodes

A selection by type  
    
### Name of XNodes

In case of the XPath evaluation requires the name of an XNode it is converted to an XDM node by [the rules above](./Concepts#converting-xnodes-to-xdm-nodes). The name of this XDM node is the name of the XNode.

### Atomization of XNodes

In case of the XPath evaluation requires the atomization of an XNode it is converted to an XDM node by [the rules above](./Concepts#converting-xnodes-to-xdm-nodes). The atomization of this XDM node is the result of the atomization of the XNode.

### Document Order

The document order of the XNodes is equal to the order they occur in the X(ml)² tree.

### Identity of XNodes

Two XNodes are identical if

* both are `<document>`s and they have equal `id`-attributes *OR*
* they are descendants of identical <document>`s and the same number of preceding XNodes. 

### Base URI of XNodes

The base URI of XNodes can be specified by `xml:base` attributes in the X(ml)² tree. It is inherited to all descandent XNodes.

### Other Resources

By using the functions `fn:doc`, `fn:collection`, `fn:parse-xml` or `fn:parse-xml-fragment` the requested XML resources or input XML code are parsed to X(ml)² trees and the result is one (or more) `<document>`s.

In case of generating nodes by `fn:transform` the result will be XNodes.   