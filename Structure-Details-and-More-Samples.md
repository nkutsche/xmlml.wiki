## Root Element Level

The root element `document` represents the document node of the XML document. It (may) has the following attributes:

| Attribute | Required | Description |
|---|---|---|
| `document-uri` | no | The origin URI which was provided to the parser to parse the document. |
| `id` | yes | An ID which is unique for the `document-uri` (see above) in the current XSLT process. The ID can be used to detect identity of two documents. |
| `xml:base` | no | This is the BaseURI of the document, provided by the URI Resolver (see [mlml:URI_RESOLVER](../Configuration#mlmluri_resolver)). By default this is equal to the `document-uri` attribute. |
| `line-feed-format` | no | Specifies the line feed format of the serialized document. Allowed values are `n`, `r` and `rn`. |

### Line feed format

Line feeds are represented with different characters on different systems. In XML they are usually normalized. That's why the X(ML)² grammatic only has a generic way to represent a line feed (`<nl>` element or `nl` attribute, see also [Non-relevant Whitespace](./#non-relevant_whitespace)). To preserve the original line feed format the root element has a `line-feed-format` attribute. The table below maps the values of this attribute to the origin character:

| Attribute value | Line feed character |
|---|---|
| `n` | `xA` |
| `r` | `xD` |
| `rn` | `xD` `xA` |

The choosen line feed format is detected by the content, not by the environment system. For the unusual case that a document contains line feeds in different formats the `<nl>` element is allowed to overwrite the document line feed format by an own `line-feed-format` attribute.  

## Whitespace

The following characters are meant when we are talking about whitespace:

* Space (`x20`)
* Tabulator (`x9`)
* Line feed (`xA`, `xD` or `xD` `xA`)

### Non-relevant Whitespace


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

### Line feed representation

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

### End-tag of the Element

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

### Element content

Any child nodes of the element (this excludes attribute and namespace nodes) are wrapped into a `content` element.

The attribute `space` provides the information about whitespace handling of the child text nodes. If the value is `preserve` the whitespace in the content must be represented as text nodes. If the value is `skip` the whitespace is converted to [non-relevant whitespace](./#non-relevant_whitespace).

The X(ml)² parser detects the whitespace handling on several criteria:

1. The feature [mlml:CUSTOM-STRUCTUR-ELEMENTS](../Configuration#mlmlcustom-structur-elements)
1. The `xml:space` attribute
1. The feature [mlml:STRIP-WHITESPACE](../Configuration#mlmlstrip-whitespace)
1. The DTD content model of the element (is `#PCDATA` allowed?)

### Start tag area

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

## Element `<attribute>`

The element `<attribute>` represents the following kind of nodes:

* Regular attribute nodes
* Default attributes derived by the DTD
* Namespace nodes derived by an explicit namespace declaration
* Namespace nodes inherited from an ancestor element
* The implicit `xmlns:xml` namespace node

The following sections describes how this kind of nodes are represented in X(ml)².

### Regular Attributes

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

#### Why do we need `<data>`?

The element `<data>` as content of `<value>` represents character data of the value who are representing them self.

`<data>` can be mixed in any order with `<nl>` and `<entity>`. Read more about their concepts below in the sections [text nodes](./#text_nodes) and [entities](./#entities).

### Default Attributes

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

### Namespace Declarations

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

### Inherited Namespace Nodes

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

### The XML Namespace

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


## Text Nodes

A text node is represented as `<text>`. In XDM, a text node is a single closed object but in the unparsed XML syntax a text node can be a composition of character data, entities, CDATA sections and line feeds. To represent this in X(ml)² the `<text>` contains a mix of:

* `<data>` for normal character data
* `<nl>` for line feeds (described in [Whitespace](./#Whitespace))
* `<cdata-section>` for CDATA sections
* `<entity>` for entities (described in [Entities](./#Entities))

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
* The representation of the entity is described in [Entities](./#Entities).

## Entities

In XML we know four kind of entities:

* character reference entities (e.g. `&#x20;`)
* pre-defined entities (`&amp;`, `&lt;`, ...)
* self-defined named entities 
    * with character data only as replacement (simple)
    * with structured content as replacement (complex)
    
### Character Reference Entities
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

### Pre-defined Named Entities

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


### Self-defined Simple Entities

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
    
### Complex Entities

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

#### Appending Text Nodes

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

## Other Nodes

Other type of nodes are comments and processing instructions. Let's show just some samples:



### Comment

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

### Processing Instructions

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