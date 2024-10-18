
In this document I try to describe the basic X(ml)² language concepts. In a [first part](#general-concepts) the semantic and general rules are described. In a [second, more practical part](#structure-details) I provide samples for the different XML components in the X(ml)² language.

## General Concepts

* An X(ml)² document is an alternative way representing an XML document (origin document).
* It represents (implicit or explicit) each character of the (unparsed) origin document
* It provides a tree structure similar to the [XDM](https://www.w3.org/TR/xpath-datamodel-31) node representation - the *X(ml)² tree*
    * The *X(ml)² tree* contains *XDM relevant nodes* (XNode) and *XDM non-relevant nodes* (INode)
        * An XNode is an element in the X(ml)² tree that is associated with a specific [XDM node type](https://www.w3.org/TR/xpath-datamodel-31/#Node) (see [XNodes and their Type Association](#xnodes-and-their-type-association)).
            * The nearest descendant XNodes of an XNode `XN` in the *X(ml)² tree* are *Sub XNodes* of `XN`
            * Sub XNodes of an XNode `XN` that are associated with the XDM type `attribute()` are *Attribute Sub XNodes*.
            * Sub XNodes of an XNode `XN` that are associated with the XDM type `namespace-node()` are *Namespace Sub XNodes*.
            * Sub XNodes of an XNode `XN` that are **NOT** associated with the XDM type `attribute()` or `namespace-node()` are *Child Sub XNodes*.
        * An INode is an element in the X(ml)² tree that represents a part of the origin document that has no representation in an equivalent XDM document. INodes can be:
            * Character representation INodes *OR*
            * Structure INodes
    * The X(ml)² tree is discribed by the [X(ml)² schema](https://github.com/nkutsche/xmlml/blob/main/src/main/resources/rnc/xmlml.rnc).
        
The X(ml)² schema describes how the XNodes and INodes can be structured in the X(ml)² tree. In the following the meaning of the different XNodes and INodes is described. 

### XNodes and their Type Association

The following table provides an overview of the XNodes and their associated XDM node types:

| XNode | Additional Rule | Associated XDM node type | Further Links |
|---|---|---|---|
| `<document>` |  | `document-node()` | [Root Element Level](#root-element-level) |
| `<element>` |  | `element()` | [Elements](#elements) |
| `<attribute>` | `not(@namespace = 'true' or @nsref)` | `attribute()` | [Element `<attribute>`](#element-attribute) |
| `<attribute>` | `@namespace = 'true' or @nsref` | `namespace-node()` | [Namespace Declarations](#namespace-declarations) and [Inherited Namespace Nodes](#inherited-namespace-nodes) |
| `<text>` | `not(@appending)` | `text()` | [Text Nodes](#text-nodes) |
| `<comment>` |  | `comment()` | [Comment](#comment) |
| `<pi>` |  | `processing-instruction()` | [Processing Instructions](#processing-instructions) |

Any other element in the X(ml)² tree is an INode. *Note:* this applies also to `<text>` with an attribute `appending` (see [Appending Text Nodes](#appending-text-nodes)).

### Character Representation INodes

Character representation INodes represents the characters of the input document that can not implicitly derived by the XNodes. Usualy the order of the represented characters is equal to the order of the INodes in the X(ml)² tree. If an INode represents a prefix and a suffix the character in between are represented by descendants or attributes of the INode.

| INode | Additional Rule | Description | Sample of represented characters | Further Links |
|---|---|---|---|---|
| `<xml-decl>` | | Represents the XML declaration of the input document | `<?xml` {...} `?>` | |
| `<version>` | | Represents the pseudo attribute `version` in the XML declaration | ` version="..."` | |
| `<encoding>` | | Represents the pseudo attribute `encoding` in the XML declaration |  ` encoding="..."`  | |
| `<standalone>` | | Represents the pseudo attribute `standalone` in the XML declaration | ` standalone="..."` | |
| `<doc-type-decl>` | | Represents a doctype declaration of the input document indicated by the character sequence `<!DOCTYPE` | `<!DOCTYPE` {...} `>` | |
| `<system>` | | Represents the system identifier of a doctype declaration indicated by the keyword `SYSTEM` | `SYSTEM "..."`| |
| `<public>` | | Represents the public identifier of a doctype declaration indicated by the keyword `PUBLIC` | `PUBLIC "..." "..."`| |
| `<inline>` | | Represents the inline part of a doctype declaration | `[...]` | |
| `<value>` | | Represents a quoted value. The attribute `quotes` specifies which quotation marks was used: single (`'`) or double (`"`) | `"..."` or `'...'`| |
| `<entity>` | | Represents an entity reference. This can be self-defined, pre-defined or character reference entities. | `&{...};` | |
| `<cdata-section>` | | Represents a CDATA section indicated by the character sequence `<![CDATA[` and closed with `]]>` | `<![CDATA[` {...} `]]>` | |
| `<name>` | | Specifies a node name for it's parent XNode | | |
| `<eq>` | | Represents the equal sign (`=`) for attribute or pseudo-attribute definitions | `=` | |
| `<ws>` | `@space` | Represents the repetition of the character `x20` by `N` times. `N` is specified by the `space` attribute. `x20` is only represented by `<ws>` if the character is not used to specify the value of an XNode (ignoreable whitespace) | `x20` | See [Non-relevant Whitespace](#non-relevant-whitespace) |
| `<ws>` | `@tab` | Represents the repetition of the character `x9` by `N` times. `N` is specified by the `tab` attribute. `x9` is only represented by `<ws>` if the character is not used to specify the value of an XNode (ignoreable whitespace) | `x9` | See [Non-relevant Whitespace](#non-relevant-whitespace) |
| `<ws>` | `@nl` | Represents the repetion of a line break by `N` times. `N` is specified by the `nl` attribute. A line break is only represented by `<ws>` if the character is not used to specify the value of an XNode (ignoreable whitespace) | `xA`, `xD` or `xD` `xA`| See [Non-relevant Whitespace](#non-relevant-whitespace) and [Line feed representation](#line-feed-representation) |
| `<nl>` | | Represents any line break in the document. | `xA`, `xD` or `xD` `xA` | See [Non-relevant Whitespace](#non-relevant-whitespace) and [Line feed representation](#line-feed-representation) |
| `<space>` | | Represents the repetition of the character `x20` by `N` times. `N` is specified by the `amount` attribute. If the `amount` attribute is omitted `N` is `1`. | `x20` |See [Non-relevant Whitespace](#non-relevant-whitespace) and [Line feed representation](#line-feed-representation) |
| `<tab>` | | Represents for a `<ws>` the repetition of the character `x9` by `N` times. `N` is specified by the `amount` attribute. If the `amount` attribute is omitted `N` is `1`. | `x9` | See [Non-relevant Whitespace](#non-relevant-whitespace) and [Line feed representation](#line-feed-representation) |
| `<data>` | | Represents a character sequence of a XNode value or other quoted values with no special meaning. | | |

### Structure INodes

Structure INodes are used to provide additional semantic to its content INodes.

| INode | Additional Rule | Description | Further Links |
|---|---|---|---|
| `<text>` | `@appending` | Is used to wrap characters of a text node that continues a preceding `<text>`. The `@appending` references to the `@append-id` of the continued `<text>`. | [Appending Text Nodes](#appending-text-nodes) |
| `<close-tag-space>` | | Specifies with a nested `<ws>` element a whitespace sequence which is used as suffix of the element name in an end tag.| [End-tag of the Element](#end-tag-of-the-element) |
| `<ws>` | `not(@*)` | Wrapper for the whitespace elements `<nl>`, `<space>` and `<tab>`. Any child of `<ws>` represents only whitespace of the document which is not used to specify the value of an XNode (ignoreable whitespace). | See [Non-relevant Whitespace](#non-relevant-whitespace) |
| `<content>` | | Used as wrapper of the content of an `<element>`. Any preceding sibling nodes of `<content>` in the X(ml)² tree are describing the start tag of the `<element>`. Any following sibling nodes are describing the end tag. | [Element content](#element-content) |

### Converting XNodes to XDM nodes

An XNode `XN` can be converted to an XDM node `DN(XN)` by the following rules:

* the type `T` of the node `DN(XN)` is the associated XDM node type of `XN`
* in case of `XN` is an `<attribute>` with an `nsref` attribute
    * the node name `NN` of `DN(XN)` is determinated by
        * if `nsref` is `#` -> `NN` is an empty string
        * otherwise `NN` is `nsref`
    * the node value `NV` of `DN(XN)` is determinated by
        * find the first ancestor `<element>` of `XN` as `AE`
        * find the *Attribute Sub XNode* of `AE` that has an `nsref` which equal of the `nsref` of `XN` or a `<name>` that is equal to `NN`.
        * convert it to an XDM node and (re-)use the value for `DN(XN)`
* in any other case of named nodes `XN` has a child `<name>`, from whose value (`NV`) the node name of `DN(XN)` is derived:
    * in case of `T` is `processing-instruction()`, `NV` is the node name of `DN(XN)`
    * in case of `NV` contains a `:` the QName of `DN(XN)` is created by the namespace context of `<name>`.
    * in case of `NV` contains no `:` and `T` is `attribute()`, the local name of `DN(XN)` is `NV` and the namespace URI is empty.
    * in case of `NV` contains no `:` and `T` is `element()`, the local name of `DN(XN)` is `NV` and the namespace URI is detected by:
        * find the first ancestor `<element>` of `<name>` with an `element-default-namespace` attribute
        * Take the value of the `element-default-namespace` as namespace URI.
* In case of `T` is `element()`
    * Any *Attribute Sub XNode* of `XN` is converted to an XDM node and applied as attribute to `DN(XN)`.
    * Any *Namespace Sub XNode* of `XN` is converted to an XDM node and applied as namespace-node to `DN(XN)`.
* In case of `T` is `element()` or `document-node()`
    * All *Child Sub XNodes* of `XN` are converted to XDM nodes and are applied as children to `DN(XN)` in the order as they occur in the X(ml)² tree.
* in case of `T` is a leaf node type (`attribute()`, `namespace-node()`, `text()`, `comment()`, `processing-instruction()`) the node value is determinated by following rules:
    1. in case of `XN` contains a `<value>` (`<attribute>` or `<pi>`) the value is determinated by the content of `<value>` applying the rules starting at 3.1.
    1. in case `XN` is a `<text>` and has an attribute `append-id` (`AID`)
        1. A sequence of values is determinated:
            1. the value of `XN` is determinated by the rules starting at 3.1.
            1. the value of any INode `<text>` with an `appending` attribute matching to the `AID` is determinated by the rules starting at 3.1.
        1. the order of values is determinated by the order of the corresponding `<text>` in the X(ml)² tree.
        1. the value of `XN` is the connection of the values in the sequence without any separator
    1. In any other case the content of `XN` determs the value by:
        1. the value is the sub value of each child element connected without any separator.
        1. the sub value of the child element `<data>` is the content string
        1. the sub value of `<nl>`  is the repetition of the character `C` by `N` times 
            1. if `<nl>` is a descendant of `<attribute>` `C` is `x20` (space) otherwise `C` is `xA` (line break)
            1. if `<nl>` has an attribute `amount` it determs `N` otherwise `N` is `1`
        1. the sub value of `<entity>` with a `name` attribute is determinated by its content (by this rules starting at 3.1.)
        1. the sub value of `<entity>` with a `codepoint` attribute is a single character with the [codepoint](https://www.w3.org/TR/xpath-datamodel-31/#dt-codepoint) `P`
            1. if `codepoint` is prefixed by an `x`, `P` is the decimal number obtained by converting the hexadecimal number following the `x`
            1. otherwise the value of `codepoint` is `P`
        1. the sub value of `<cdata-section>` (only available in `<text>` or `<entity>`) is determinated by its content (by this rules starting at 3.1.)

### XPath Evaluation Rules of XNodes

For the XPath evaluation of XNodes the following rules  must be applied to get standard conform evaluation results.

### Navigation on XNodes

For the XPath evaluation it is required to navigate through the X(ml)² tree with the same rules as it would be an equivalent XDM document.

This works by adaption of the XPath axes:

* An XNode is on the `parent` axis of all *Sub XNodes*.
* *Attribute Sub XNodes* of XNode `XN` can be selected only by the `attribute` axis starting from `XN`.
* *Namespace Sub XNodes* of XNode `XN` can be selected only by the `namespace` axis starting from `XN`.
* *Child Sub XNodes* of XNode `XN`
    * are on the `child` axis of `XN`
    * are siblings in that order as they occur in the X(ml)² tree
* Any other axis can be derived from that adapted axes (e.g. `ancestor` are the recursive usage of the `parent` axis).
    
### Node type of XNodes

XNode are selected by their [associated type](#xnodes-and-their-type-association). 
    
#### Name of XNodes

In case of the XPath evaluation requires the name of an XNode it is converted to an XDM node by [the rules above](#converting-xnodes-to-xdm-nodes). The name of this XDM node is the name of the XNode.

#### Atomization of XNodes

In case of the XPath evaluation requires the atomization of an XNode it is converted to an XDM node by [the rules above](#converting-xnodes-to-xdm-nodes). The atomization of this XDM node is the result of the atomization of the XNode.

**Note:** the X(ml)² XPath Engine ist not schema-aware. The atomized values are always untyped.

#### Document Order

The document order of the XNodes is equal to the order they occur in the X(ml)² tree.

#### Identity of XNodes

Two XNodes are identical if

* both are `<document>`s and they have equal `id`-attributes *OR*
* they are descendants of identical `<document>`s and the same number of preceding XNodes. 

#### Base URI of XNodes

The base URI of XNodes can be specified by `xml:base` attributes in the X(ml)² tree. It is inherited to all descandent XNodes.

### Other Resources

By using the functions `fn:doc`, `fn:collection`, `fn:parse-xml` or `fn:parse-xml-fragment` the requested XML resources or input XML code are parsed to X(ml)² trees and the result is one (or more) `<document>`s.

In case of generating nodes by `fn:transform` the result will be XNodes.  

------------------

## Structure Details

### Root Element Level

The root element `document` represents the document node of the XML document. It (may) has the following attributes:

| Attribute | Required | Description |
|---|---|---|
| `document-uri` | no | The origin URI which was provided to the parser to parse the document. |
| `id` | yes | An ID which is unique for the `document-uri` (see above) in the current XSLT process. The ID can be used to detect identity of two documents. |
| `xml:base` | no | This is the BaseURI of the document, provided by the URI Resolver (see [mlml:URI_RESOLVER](./Configuration#mlmluri_resolver)). By default this is equal to the `document-uri` attribute. |
| `line-feed-format` | no | Specifies the line feed format of the serialized document. Allowed values are `n`, `r` and `rn`. |

#### Line feed format

Line feeds are represented with different characters on different systems. In XML they are usually normalized. That's why the X(ML)² grammatic only has a generic way to represent a line feed (`<nl>` element or `nl` attribute, see also [Non-relevant Whitespace](#non-relevant-whitespace)). To preserve the original line feed format the root element has a `line-feed-format` attribute. The table below maps the values of this attribute to the origin character:

| Attribute value | Line feed character |
|---|---|
| `n` | `xA` |
| `r` | `xD` |
| `rn` | `xD` `xA` |

The choosen line feed format is detected by the content, not by the environment system. For the unusual case that a document contains line feeds in different formats the `<nl>` element is allowed to overwrite the document line feed format by an own `line-feed-format` attribute.  

### Whitespace

The following characters are meant when we are talking about whitespace:

* Space (`x20`)
* Tabulator (`x9`)
* Line feed (`xA`, `xD` or `xD` `xA`)

#### Non-relevant Whitespace


The XML syntax allows at several places whitespace which is not represented in the XDM tree. 

Samples are:

* outside of the root element
* in the XML declaration between the psudo attributes
* inside of element tags: after the name or or between attributes
* ...

Whitespace which is not represented in the XDM tree is represented in the X(ML)² tree as `ws` elements.

There are two ways of using the `ws` element:

1. Simple: The `ws` element has one of the attributes `space` (`x20`), `tab` (`x9`) or `nl` (line feed). The attribute value indicates with an integer how many consecutive characters are represented.
1. Mixed: The `ws` element contains one or more child elements of `<space>` (`x20`), `<tab>` (`x9`) or `<nl>`. Each element may have an attribute `amount` indicates with an integer how many consecutive characters are represented. The default value of the `amount` attribute is `1`.

Samples:

Origin XML  

```xml
   
		<root   ></root>
```

The document starts with three spaces followed by a line feed (`xA`) and two tabulators. The element name in the start tag of the root element is followed by three spaces. 

That would be the X(ml)² representation of the above document:

```xml
<document ... line-feed-format="n">
    <ws>
        <space amount="3"/>
        <nl/>
        <tab amount="2"/>
    </ws>
    <element>
        <name>root</name>
        <!-- ... -->
        <ws space="3"/>
    </element>
</document>
```

#### Line feed representation

Any line feed of the unparsed document is represented in the X(ml)² tree as `<nl>` or as `<ws nl="">`, regardless of whether it is relevant for the XDM tree or not - whereby the latter is of course reserved for non-relevant line feeds. A `<nl>` represents always one or more (with `amount=""`) generic line feeds, regardless of the [line feed format](#line-feed-format). As described above, with `<nl line-feed-format="n|r|rn">` the line feed format can deviat from the document format.

Read more about relevant line feeds in [Text Nodes](#text-nodes)

#### Elements

The element `<element>` represents an element in the X(ml)² tree. The following special details are worth mentioning.


##### Element QName

If the element name is prefixed it is resolved in the namespace context of the `<name>` element. 

Origin XML:

```xml
<nk:root xmlns:nk="http://www.nkutsche.com"></nk:root>
```

Element in the X(ml)² representation:

```xml
<element xmlns:nk="http://www.nkutsche.com">
    <name>nk:root</name>
    <!-- ... -->
</element>
```

For the case that the element name is unprefixed but not in the default namespace the `<element>` knows an attribute `element-default-namespace`. This is applied to the unprefixed element name. 

Origin XML:

```xml
<root xmlns="http://www.nkutsche.com"></root>
```

Element in the X(ml)² representation:

```xml
<element element-default-namespace="http://www.nkutsche.com">
    <name>root</name>
    <!-- ... -->
</element>
```

The `element-default-namespace` attribute is also inheried to all descendant elements as long as it is not overwritten.

#### End-tag of the Element

The end tag of an element has usually no representation in the X(ml)² tree. If the closing tag of an empty element is collapsed this is marked by the attribute `collapsed="true"`.

Origin XML:

```xml
<root/>
```

Element in the X(ml)² representation:

```xml
<element collapsed="true">
    <name>root</name>
    <!-- ... -->
</element>
```

In the most other cases the end tag can be derived by the element name. Only if the element name has a whitespace suffix, this must be represented. Therefor the `<element>` can have a `<close-tag-space>` as last child which contains exactly one `<ws>` element. 

Origin XML:

```xml
<root></root   >
```

Element in the X(ml)² representation:

```xml
<element>
    <name>root</name>
    <!-- ... -->
    <close-tag-space>
        <ws space="3"/>
    </close-tag-space>
</element>
```

#### Element content

Any child nodes of the element (this excludes attribute and namespace nodes) are wrapped into a `content` element.

The attribute `space` provides the information about whitespace handling of the child text nodes. If the value is `preserve` the whitespace in the content must be represented as text nodes. If the value is `skip` the whitespace is converted to [non-relevant whitespace](#non-relevant-whitespace).

The X(ml)² parser detects the whitespace handling on several criteria:

1. The feature [mlml:CUSTOM-STRUCTUR-ELEMENTS](./Configuration#mlmlcustom-structur-elements)
1. The `xml:space` attribute
1. The feature [mlml:STRIP-WHITESPACE](./Configuration#mlmlstrip-whitespace)
1. The DTD content model of the element (is `#PCDATA` allowed?)

#### Start tag area

The start tag area is described by anything in `<element>` which is not `<content>` or `<close-tag-space>`. This includes the `<name>`, all attribute and namespaces. Whitespace which precedes an attribute (or namespace) is counted as part of the attribute/namespace. Only the whitespace which follows the last attribute/namespace declaration is represented in the start tag area.

Origin XML:

```xml
<root
attribute="value"   ></root>
```

Element in the X(ml)² representation:

```xml
<element>
    <name>root</name>
    <!-- ... -->
    <attribute>
        <ws nl="1"/>
        <!-- ... -->
    </attribute>
    <ws space="3"/>
</element>
```

More details about the `<attribute>` can be found below.

### Element `<attribute>`

The element `<attribute>` represents the following kind of nodes:

* Regular attribute nodes
* Default attributes derived by the DTD
* Namespace nodes derived by an explicit namespace declaration
* Namespace nodes inherited from an ancestor element
* The implicit `xmlns:xml` namespace node

The following sections describes how this kind of nodes are represented in X(ml)².

#### Regular Attributes

The general content model of `<attribute>` is `(<ws>, <name>, <ws>?, <eq>, <ws>?, <value>)`. So a simple attribute represnetation is straight forward:

Origin XML:

```xml
<root attribute-name="attribute-value"/>
```

Attribute in the X(ml)² representation:

```xml
<attribute>
    <ws space="1"/>
    <name>attribute-name</name>
    <eq/>
    <value>
        <data>attribute-value</data>
    </value>
</attribute>
```

Remarkable:

* As shown above the `<ws>` describes the whitespace that precedes the attribute name. As any attribute requires a preceding whitespace this the `<ws>` is required as first child of `<attribute>`.
* The `<name>` works the same, as for elements. The name could be a qualified name with prefix which has to be resolved in the namespace context. The only difference is that unprefixed attribute names are in XML always in the NULL namespace. So the `element-default-namespace` is ignored for unprefixed attribute names.
* The `<value>` represents the quoted value of the attribute. By default double quotes are used. With `quotes="single"` single quotes are used.
    * See below why the content is wrapped in `<data>`.

##### Why do we need `<data>`?

The element `<data>` as content of `<value>` represents character data of the value who are representing them self.

`<data>` can be mixed in any order with `<nl>` and `<entity>`. Read more about their concepts below in the sections [text nodes](#text-nodes) and [entities](#entities).

#### Default Attributes

An attribute can be marked as *default attribute* with `default="true"`. In this case the attribute is not present in the unparsed XML document, but in the XDM tree and so as well in the X(ml)² tree.

To get an example it requires some DTD (inline) code.

Origin XML:

```xml
<!DOCTYPE root [
<!-- ... -->
<!ATTLIST root default-attribute CDATA "default-value">
]>
<root/>
```

Attribute in the X(ml)² representation:

```xml
<attribute default="true" type="CDATA">
    <ws space="1"/>
    <name>default-attribute</name>
    <eq/>
    <value>
        <data>default-value</data>
    </value>
</attribute>
```

Remarkable:

* though the unparsed document has no representation for this attribute the only difference to a regular attribute is the `default="true"`. By removing it this attribute would be serialized as a regular attribute in the usual syntax (`<root default-attribute="default-value"/>`).
* the `type="CDATA"` comes from the DTD declaration. This is not specific only for default attributes but for any attribute which is declared by a DTD. Other types could be for instance `ID` or `IDREF`.

#### Namespace Declarations

Namespace declarations are special attributes in XML. They are using the same syntax but have a special and preserved prefix `xmlns:`. In X(ml)² the namespace declaration are represented as `<attribute namespace="true">`. 

Origin XML:

```xml
<root xmlns:nk="http://www.nkutsche.com"/>
```

Namespace declaration in the X(ml)² representation:

```xml
<attribute namespace="true">
    <ws space="1"/>
    <name>nk</name>
    <eq/>
    <value>
        <data>http://www.nkutsche.com</data>
    </value>
</attribute>
```

Remarkable:

* Beside of the `namespace="true"` there is one important difference to regular attributes: the `<name>` has no `xmlns:` prefix. The prefix is implicit as we know that this is a namespace and not a regular attribute. For default namespace declarations the `<name>` is empty:

Origin XML:

```xml
<root xmlns="http://www.nkutsche.com"/>
```

Namespace declaration in the X(ml)² representation:

```xml
<attribute namespace="true">
    <ws space="1"/>
    <name/>
    <eq/>
    <value>
        <data>http://www.nkutsche.com</data>
    </value>
</attribute>
```

#### Inherited Namespace Nodes

A special feature of namespace declarations is that they are inherited by all descendant elements which do not overwrite them. As those inherited namespace nodes have their own identity in the XDM tree they must have also it's own representation in X(ml)². To keep it as lean as possible those inherited nodes are just references to the declarations by the namespace name.

Origin XML:

```xml
<root xmlns:nk="http://www.nkutsche.com" xmlns="http://www.nkutsche.com/default">
    <child/>
</root>
```

Representation of the root element in the X(ml)² tree:

```xml
<element xmlns:nk="http://www.nkutsche.com"
    element-default-namespace="http://www.nkutsche.com/default">
    <name>root</name>
    <!-- ... -->
    <attribute namespace="true">
        <ws space="1"/>
        <name>nk</name>
        <eq/>
        <value>
            <data>http://www.nkutsche.com</data>
        </value>
    </attribute>
    <attribute namespace="true">
        <ws space="1"/>
        <name/>
        <eq/>
        <value>
            <data>http://www.nkutsche.com/default</data>
        </value>
    </attribute>
    <content space="preserve">
        <!-- ... -->
        <element collapsed="true">
            <name>child</name>
            <!-- ... -->
            <attribute nsref="nk"/>
            <attribute nsref="#"/>
        </element>
        <!-- ... -->
    </content>
</element>
```

Remarkable:

* The `<attribute nsref="nk"/>` represents the inherited namespace node of the element `child`. It is inherited by the declaration of the next ancestor with a namespace declaration with the name `nk`.
* A special case is the `<attribute nsref="#"/>`. The `#` references to the default namespace. So it represents the inherited default namespace node. 

#### The XML Namespace

A special namespace node is the XML namespace `xmlns:xml="http://www.w3.org/XML/1998/namespace"`. This namespace is always declared by default to the root element of an XML document so that is inherited to all elements of the document as well. That's why in the X(ml)² tree any root element has a corresponding namespace declaration (`namespace="true"`) which is marked as default attribute (`default="true"`) and any children has a regarding inherited namespace node reference. 

Origin XML:

```xml
<root><child/><child/></root>
```

Representation of the root element in the X(ml)² tree:

```xml
<element>
    <name>root</name>
    <attribute default="true" namespace="true">
        <ws space="1"/>
        <name>xml</name>
        <eq/>
        <value>
            <data>http://www.w3.org/XML/1998/namespace</data>
        </value>
    </attribute>
    <content space="preserve">
        <element collapsed="true">
            <name>child</name>
            <attribute nsref="xml"/>
        </element>
        <element collapsed="true">
            <name>child</name>
            <attribute nsref="xml"/>
        </element>
    </content>
</element>
```

Remarkable:

* The combination of `default="true"` and `namespace="true"` in not preserved only for the XML namespace. It is allowed in DTDs to declare custom namespace declarations by default attributes. They are represented in the same way. 


### Text Nodes

A text node is represented as `<text>`. In XDM, a text node is a single closed object but in the unparsed XML syntax a text node can be a composition of character data, entities, CDATA sections and line feeds. To represent this in X(ml)² the `<text>` contains a mix of:

* `<data>` for normal character data
* `<nl>` for line feeds (described in [Whitespace](#Whitespace))
* `<cdata-section>` for CDATA sections
* `<entity>` for entities (described in [Entities](#Entities))

Origin XML:

```xml
<root>text content&amp;
   <![CDATA[cdata section content]]>
</root>
```

Representation of the text node in the X(ml)² tree:

```xml
<text>
    <data>text content</data>
    <entity name="amp"><!-- ... --></entity>
    <nl/>
    <data>   </data>
    <cdata-section>
        <data>cdata section content</data>
    </cdata-section>
    <nl/>
</text>
```

Remarkable:

* In opposite of the line feed, the other whitespace is represented as regular character data (`<data>`).
* The CDATA section contains also `<data>` as it may contain also line feeds which would be represented also as `<nl>`.
* The representation of the entity is described in [Entities](#Entities).

### Entities

In XML we know four kind of entities:

* character reference entities (e.g. `&#x20;`)
* pre-defined entities (`&amp;`, `&lt;`, ...)
* self-defined named entities 
    * with character data only as replacement (simple)
    * with structured content as replacement (complex)
    
#### Character Reference Entities
The charachteristics of those entities are

* they have only a single character as replacement. 
* they are referincing the character by a unicode codepoint 
*   either with a hexadecimal value or with a decimal value. 
* the (hexa)decimal value can mean the same thing in different forms (`&#xA;`, `&#x000a;`, `&#10;`) 

Sample:

```xml
<root>&#x20;&#x0020;&#32;</root>
```

Representation of the text node in the X(ml)² tree:

```xml
<text>
    <entity codepoint="x20"/>
    <entity codepoint="x0020"/>
    <entity codepoint="32"/>
</text>
```

Remarkable: the codepoint reference (e.g. `condepoint="x20"`) is preserved unchanged that the original entity can be reproduced.

#### Pre-defined Named Entities

The charachteristics of those entities are

* there is only a slow number of pre-defined names:
    * `gt` → `>`
    * `lt` → `<`
    * `amp` → `&`
    * `quot` → `"`
    * `apos` → `'`
* the replacement is a fix single character. 


Sample:

```xml
<root>&gt;&lt;</root>
```

Representation of the text node in the X(ml)² tree:

```xml
<text>
    <entity name="gt">
        <data>></data>
    </entity>
    <entity name="lt">
        <data>&lt;</data>
    </entity>
</text>
```

Remarkable:

* the `name="..."` preserves the entity name
* the `<data>` contains the replacement


#### Self-defined Simple Entities

The charachteristics of those entities are

* they requires a definition in the DTD (`<!ENTITY ...>`)
* they have a self defined reference name
* the replacement contains only:
    * character data,
    * line feeds,
    * nested entities:
        * character reference entities,
        * pre-defined entities or
        * other self-defined simple(!) entities
    
Sample:

```xml
<!DOCTYPE root [
<!ENTITY nested-entity "-nested-value">
<!ENTITY entity-name "entity-value
&nested-entity;">
]>
<root>&entity-name;</root>
```

Representation of the text node in the X(ml)² tree:

```xml
<text>
    <entity name="entity-name">
        <data>entity-value</data>
        <nl/>
        <entity name="nested-entity">
            <data>-nested-value</data>
        </entity>
    </entity>
</text>
```

Remarkable:

* the X(ml)² structure makes no difference between pre-defined entities and self-defined simple entities.
* the replacement can be a mix of
    * `<data>`
    * `<nl>`
    * `<entity>`
    
#### Complex Entities

The charachteristics of those entities are

* they requires a definition in the DTD (`<!ENTITY ...>`)
* they have a self defined reference name
* the replacement 
    * contains structured content as elements and other type of nodes
    * is no more only a part of a single text node
    * insterts a sub tree into the document
    
Sample:

```xml
<!DOCTYPE root [
<!ENTITY structured-entity "<replacement><child/></replacement>">
]>
<root>&structured-entity;</root>
```

Representation of the element `root` in the X(ml)² tree:

```xml
<element>
    <name>root</name>
    <!-- ... -->
    <content space="preserve">
        <entity name="structured-entity" complex="true">
            <element>
                <name>replacement</name>
                <attribute nsref="xml"/>
                <content space="preserve">
                    <element collapsed="true">
                        <name>child</name>
                        <attribute nsref="xml"/>
                    </element>
                </content>
            </element>
        </entity>
    </content>
</element>
```

Remarkable:

* the structured entity is content level not under a text node (like the other entities)
* it is marked with `complex="true"` 
* as replacement the `<entity>` can contain the same content as the surrounding `<content>` 

##### Appending Text Nodes

If a complex entity is inserted directly after a text node and its replacement starts with character data the character data appends the text node. In the X(ml)² tree this is a special case that multiple `<text>` are connected to represent a single text node. 


Sample:

```xml
<!DOCTYPE root [
<!ENTITY structured-entity "-start-<replacement/>-end-">
]>
<root>before-&structured-entity;-after</root>
```

Representation of the content of the element `root` in the X(ml)² tree:

```xml
<content space="preserve">
    <text append-id="t1">
        <data>before-</data>
    </text>
    <entity name="structured-entity" complex="true">
        <text appending="t1">
            <data>-start-</data>
        </text>
        <element collapsed="true">
            <name>replacement</name>
            <attribute nsref="xml"/>
        </element>
        <text append-id="t3">
            <data>-end-</data>
        </text>
    </entity>
    <text appending="t3">
        <data>-after</data>
    </text>
</content>
```

Remarkable:

* the first `<text>` ("before-") is appended by the first `<text>` in the entity replacement ("-start-").
    * the `append-id="t1"` marks the `<text>` as appended and specifies the appending ID for referencing
    * the `appending="t1"` marks the `<text>` as appending the `<text>` with the corresponding appending ID
* the same rules for the last `<text>` in the entity replacement ("-end-") as appended and the last `<text>` in the content ("-after") as appending.

### Other Nodes

Other type of nodes are comments and processing instructions. Let's show just some samples:



#### Comment

Sample:

```xml
<!-- comment content with some code 
    <code> 
-->
<root/>
```

Representation of the comment in the X(ml)² tree:

```xml
<comment>
    <data> comment content with some code </data>
    <nl/>
    <data>    &lt;code&gt; </data>
    <nl/>
</comment>
```

#### Processing Instructions

Sample:

```xml
<?pi-target 
pseudo-attribute="pseudo-value"?>
<root/>
```

Representation of the PI in the X(ml)² tree:

```xml
<pi>
    <name>pi-target</name>
    <ws>
        <space/>
        <nl/>
    </ws>
    <value>
        <data>pseudo-attribute="pseudo-value"</data>
    </value>
</pi>
```