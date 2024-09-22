# The X(ML)² Project

The X(ML)² - or XmlML - structure enables to work on an XML document nodes (XDM tree) but also enables to reconstruct each character of the origin XML syntax. 

The project provides an XML parser, serializer and XDM tree converter as XSLT function library.

## Sample

```xml
<?xml version="1.0" encoding="UTF-8"?>
<foo>
   <bar a='value'>baz</bar>
</foo>
```

The above XML is parsed to the following XmlML tree:

```xml
<document xmlns="http://www.nkutsche.com/xmlml" line-feed-format="n">
    <xml-decl>
        <version>
            <ws space="1"/>
            <name/>
            <eq/>
            <value>
                <data>1.0</data>
            </value>
        </version>
        <encoding>
            <ws space="1"/>
            <name/>
            <eq/>
            <value>
                <data>UTF-8</data>
            </value>
        </encoding>
    </xml-decl>
    <ws nl="1"/>
    <element>
        <name>foo</name>
        <content space="preserve">
            <text>
                <nl/>
                <data>   </data>
            </text>
            <element>
                <name>bar</name>
                <attribute>
                    <ws space="1"/>
                    <name>a</name>
                    <eq/>
                    <value quotes="single">
                        <data>value</data>
                    </value>
                </attribute>
                <content space="preserve">
                    <text>
                        <data>baz</data>
                    </text>
                </content>
            </element>
            <text>
                <nl/>
            </text>
        </content>
    </element>
</document>
```

## Integration

This project uses the [XSLT Package Handler](https://github.com/nkutsche/xslt-package-handler). 

**Note:** There is a more detailed but general description how to include modules using the XSLT Package Handler [here](https://github.com/nkutsche/xslt-package-handler#how-to-use). The following description is just a summary of the important points inclusive the project specific informations and adjustments. 

### Maven Settings

Add to your Maven pom.xml:

```xml
<dependencies>
    [...]
    <dependency>
        <groupId>com.nkutsche</groupId>
        <artifactId>xmlml</artifactId>
        <version>{xmlml.project.version}</version>
    </dependency>
    <dependency>
        <groupId>com.nkutsche</groupId>
        <artifactId>xslt-pkg-managerXXX</artifactId>
        <version>2.0.0</version>
    </dependency>
</dependencies>

[...]
    
<repositories>
    [...]
    <repository>
        <id>d2t-nexus-public</id>
        <url>https://repo.data2type.de/repository/maven-public/</url>
        <releases>
            <enabled>true</enabled>
        </releases>
    </repository>
</repositories>
```

**IMPORTANT:** Replace `XXX` with `100`, `110` or `120` depending on if you use Saxon 10.x, 11.x or 12.x in your project.

### Saxon Setup

1. Check that all dependency jars are in your classpath. This includes the project jar (`xmlml-X.Y.Z.jar`) and those from the Package Manager (e.g. `xslt-pkg-manager100-2.0.0.jar`, ...). Usually Maven should manage this for you.
1. Add to your Saxon call the argument `-init:com.nkutsche.xslt.pkg.handler.PackageManager`. 

Sample:

```bash
java -cp $classpath net.sf.saxon.Transform -init:com.nkutsche.xslt.pkg.handler.PackageManager ...
```

### Package usage in XSLT.

Add to your Main stylesheet the following on top level:

```xml
<xsl:use-package name="http://www.nkutsche.com/xmlml" package-version="*"/>
```


## Function API

The following functions are provided by the X(ML)² XSLT Package:

```xquery

mlml:parse($href as xs:string) as element(mlml:document)
mlml:parse($href as xs:string, $config as map(*)) as element(mlml:document)
mlml:doc($xmlml-document as element(mlml:document)) as document-node()
mlml:as-node($node as element()) as node()?
mlml:serialize($xmlml-document as element(mlml:document)) as xs:string
mlml:serialize-node($nodes as element()*) as xs:string
mlml:parse-external-dtd($href as xs:string, $pubId as xs:string?) as element(dtdml:dtd)?
mlml:parse-external-dtd($href as xs:string, $pubId as xs:string?, $config as map(*)) as element(dtdml:dtd)?
```

The following namespaces binding was used:


| Prefix | Namespace URI |
|---|---|
| `mlml` | `http://www.nkutsche.com/xmlml` |
| `dtdml` | `http://www.nkutsche.com/dtdml` |
| `xs` | `http://www.w3.org/2001/XMLSchema` |

### Function `mlml:parse`

Parses an XML file provided by `$href` argument and returns the `mlml:document` root element of the corresponding X(ML)² tree.

With an optional second argument `$config` a configuration map can be provided. See [Configuration section](https://github.com/nkutsche/xmlml/wiki#configuration) for more details. If the second argument is ommitted the default config is detected. Providing an empty map (`map{}`) has the same effect.

### Function `mlml:doc`

Converts a `mlml:document` element provided as argument `$xmlml-document` to an equivalent XDM document-node. 

*Note:* The current implementation is not deterministic: if the function is called twice with the same XmlML document as input, it will create every time a new XDM document node. That means that `mlml:doc($xmlml) is mlml:doc($xmlml)` will always be `false`.



### Function `mlml:as-node`

Converts one or more XmlML nodes provided as argument `$nodes` to equivalent XDM nodes. 

*Note:* The current implementation is not deterministic: if the function is called twice with the same input nodes, it will create every time new XDM nodes. That means that `mlml:as-node($xmlml-node) is mlml:as-node($xmlml-node)` will always be `false`.

### Function `mlml:serialize`

Receives a `mlml:document` element provided as argument `$xmlml-document` and returns the serialized document as string.

### Function `mlml:serialize-node`

Receives one or more XmlML nodes provided as argument `$nodes` and returns a string which is created by the concatination of the serialization of each node in `$nodes`.

### Function `mlml:parse-external-dtd`

Parses a DTD file provided by `$href` argument and returns a tree describing the DTD content. The RelaxNG schema [dtdml.rnc](https://github.com/nkutsche/xmlml/blob/main/src/main/resources/rnc/dtdml.rnc) describes the returned structure.

The second argument `$pubId` can be used to provide a public identifier. A configured entity resolver may use the public identifier for lookup of the effective resource of the DTD file.

With an optional third argument `$config` a configuration map can be provided. See [Configuration section](https://github.com/nkutsche/xmlml/wiki#configuration) for more details. If the third argument is ommitted the default config is detected. Providing an empty map (`map{}`) has the same effect.

## Configuration

The parser config is an XDM map from type `map(xs:QName, item()*)`. Each available feature is detected by a specific qualified name. The namespace is alway `http://www.nkutsche.com/xmlml/parser/features/` (prefix `mlpf`). Any feature name is also available as global variable with the `final` visibility. Thereby the variable name of the feature `mlpf:EXAMPLE-FEATURE` is `mlml:EXAMPLE-FEATURE`.  

### Default Config

Some parser features are relative to features of Xerces which is regularly used as the underlying XML parser by Saxon. If there is no custom configuration the XmlML parser will try to detect the configuration of the underlying Xerces for these features. The main goal is to achieve similar parsing results.

### Features

#### mlml:STRIP-WHITESPACE

* QName: `mlpf:STRIP-WHITESPACE` (`$mlml:STRIP-WHITESPACE`)
* Type: `xs:string`
* Allowed values: `all`, `ignorable`, `none`
* Default: detected by underlying Xerces configuration

Configures if text nodes which contains only whitespace characters (`x9`, `x10`, `x13`, `x20`) should be treated as regular text nodes (`<text>`) or ignorable whitespace (`<ws>`). Note that text nodes which are descendants of an element which are marked with `@xml:space='preserve'` are never treated as ignorable whitespace. 

Meaning of the values:

* `all` → any whitespace node are treated as ignorable whitespace
* `ignoreable` → only whitespace nodes that are children of an element that has a DTD content model that prevents text content are treated as ignoreable whitespace.
* `none` → no whitespace node are treated as ignorable whitespace

#### mlml:RESOLVE-DTD-URIS

* QName: `mlpf:RESOLVE-DTD-URIS` (`$mlml:RESOLVE-DTD-URIS`)
* Type: `xs:boolean`
* Default: detected by underlying Xerces configuration

*NOT IMPLEMENTED YET.*

#### mlml:EXPAND-DEFAULT-ATTRIBUTES

* QName: `mlpf:EXPAND-DEFAULT-ATTRIBUTES` (`$mlml:EXPAND-DEFAULT-ATTRIBUTES`)
* Type: `xs:boolean`
* Default: detected by underlying Xerces configuration

*NOT IMPLEMENTED YET.*

#### mlml:URI_RESOLVER

* QName: `mlpf:URI_RESOLVER` (`$mlml:URI_RESOLVER`)
* Type: `function($href as xs:string, $baseUri as xs:string) as map(xs:string, xs:string)?`
* Default: build in URI resolver based on the XPath function `unparsed-text()`

The URI resolver must be a function which expects two arguments from type `xs:string`. The first argument (`$href`) is the URI which has to be resolved. The second argument (`$baseUri`) is used as base URI to resolve `$href` if it is relative. 

Return value must describe the resource which should be assigned to the requested URI. If the return value is not an empty sequence it must be a map with the following fields:

| Key | Description | Required |
|---|---|---|
| `base-uri` | The new base URI of the returned resource | Yes |
| `content` | The string content of the returned resource | Yes |
| `mediatype` | The media type of the returned resource | NO |
| `linefeed` | The line feed format. Posible values are: `'n', 'r', 'rn'` | NO |

If the result of the URI resolver is an empty sequence, the build in URI resolver is used to resolve the URI request.

#### mlml:ENTITY_RESOLVER

* QName: `mlpf:ENTITY_RESOLVER` (`$mlml:ENTITY_RESOLVER`)
* Type: `function($publicId as xs:string?, $systemId as xs:string?) as map(xs:string, xs:string)?`
* Default: #unset

The entity resolver must be a function which expects two arguments from type `xs:string?`. The first argument (`$publicId`) is used as public identifier, the second argument (`$systemId`) is used as system ID. The entity works similar to the URI resolver with the following differences:

* The entity resolver is called only for external entity references.
* The enitty resolver is called at first. If it returns an empty sequence the URI resolver is called.

#### mlml:IGNORE-INLINE-DTD-PIS

* QName: `mlpf:IGNORE-INLINE-DTD-PIS` (`$mlml:IGNORE-INLINE-DTD-PIS`)
* Type: `xs:boolean`
* Default: detected by underlying Xerces configuration

It is allowed to insert processing instructions into the internal subset of a doctype declartion.

```xml
<!DOCTYPE root [
<?inline-dtd-pi?>
]>
```

If the value of the feature `$mlml:IGNORE-INLINE-DTD-PIS` is `true` these PIs are ignored. Otherwise they are recognized as children of the root node.

#### mlml:CUSTOM-STRUCTUR-ELEMENTS

* QName: `mlpf:CUSTOM-STRUCTUR-ELEMENTS` (`$mlml:CUSTOM-STRUCTUR-ELEMENTS`)
* Type: `function($result as element(mlml:document)) as element()*`
* Default: #unset

If set the value must be a function which expects a provisional result of the parsing process as first argument. The function may return additional XmlML elements who's content model should be treated as structured (not mixed-content). This feature is used to overwrite the default detection of whitespace stripping (see [mlml:STRIP-WHITESPACE](https://github.com/nkutsche/xmlml/wiki#mlmlstrip-whitespace)).

*Note:* the returned XmlML elements *must* be the origin instances of the elements. Copy of elements as results are ignored.

#### mlml:IGNORE-EXTERNAL-DTD

* QName: `mlpf:IGNORE-EXTERNAL-DTD` (`$mlml:IGNORE-EXTERNAL-DTD`)
* Type: `xs:boolean`
* Default: `false`

Ignores the reference to an external DTD in the Doctype declaration.

#### mlml:IGNORE-INLINE-DTD

* QName: `mlpf:IGNORE-INLINE-DTD` (`$mlml:IGNORE-INLINE-DTD`)
* Type: `xs:boolean`
* Default: `false`

Ignores the internal subset of a Doctype declaration.

#### mlml:IGNORE-UNDECLARED-ENTITIES

* QName: `mlpf:IGNORE-UNDECLARED-ENTITIES` (`$mlml:IGNORE-UNDECLARED-ENTITIES`)
* Type: `xs:boolean`
* Default: `false`

If `false` named entities with not available declarations are causing a parsing error. If `true` the parsing error is not thrown and an empty string is used as value of the entity.

#### mlml:PARSER-LOG-LEVEL

* QName: `mlpf:PARSER-LOG-LEVEL` (`$mlml:PARSER-LOG-LEVEL`)
* Type: `xs:string`
* Allowed values (in breakets corresponding global variables): 
    * `VERBOSE` (`$mlml:LOG-LEVEL-VERBOSE`) 
    * `DEBUG` (`$mlml:LOG-LEVEL-DEBUG`)
    * `WARNING` (`$mlml:LOG-LEVEL-WARN`)
    * `ERROR` (`$mlml:LOG-LEVEL-ERROR`)

Log level of the parser log messages. 

## Structure Details and More Samples

### Root Element Level

The root element `document` represents the document node of the XML document. It (may) has the following attributes:

| Attribute | Required | Description |
|---|---|---|
| `document-uri` | no | The origin URI which was provided to the parser to parse the document. |
| `id` | yes | An ID which is unique for the `document-uri` (see above) in the current XSLT process. The ID can be used to detect identity of two documents. |
| `xml:base` | no | This is the BaseURI of the document, provided by the URI Resolver (see [mlml:URI_RESOLVER](./#mlmluri_resolver)). By default this is equal to the `document-uri` attribute. |
| `line-feed-format` | no | Specifies the line feed format of the serialized document. Allowed values are `n`, `r` and `rn`. |

#### Line feed format

Line feeds are represented with different characters on different systems. In XML they are usually normalized. That's why the X(ML)² grammatic only has a generic way to represent a line feed (`<nl>` element or `nl` attribute, see also [Non-relevant Whitespace](./#non-relevant_whitespace)). To preserve the original line feed format the root element has a `line-feed-format` attribute. The table below maps the values of this attribute to the origin character:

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

Any line feed of the unparsed document is represented in the X(ml)² tree as `<nl>` or as `<ws nl="">`, regardless of whether it is relevant for the XDM tree or not - whereby the latter is of course reserved for non-relevant line feeds. A `<nl>` represents always one or more (with `amount=""`) generic line feeds, regardless of the [line feed format](./#line_feed_format). As described above, with `<nl line-feed-format="n|r|rn">` the line feed format can deviat from the document format.

Read more about relevant line feeds in [Text Nodes](./#text_nodes)

### Elements

The element `<element>` represents an element in the X(ml)² tree. The following special details are worth mentioning.


#### Element QName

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

The attribute `space` provides the information about whitespace handling of the child text nodes. If the value is `preserve` the whitespace in the content must be represented as text nodes. If the value is `skip` the whitespace is converted to [non-relevant whitespace](./#non-relevant_whitespace).

The X(ml)² parser detects the whitespace handling on several criteria:

1. The feature [mlml:CUSTOM-STRUCTUR-ELEMENTS](./#mlmlcustom-structur-elements)
1. The `xml:space` attribute
1. The feature [mlml:STRIP-WHITESPACE](./#mlmlstrip-whitespace)
1. The DTD content model of the element (is `#PCDATA` allowed?)
