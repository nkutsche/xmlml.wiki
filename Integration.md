# Integration

This project uses the [XSLT Package Handler](https://github.com/nkutsche/xslt-package-handler). 

**Note:** There is a more detailed but general description how to include modules using the XSLT Package Handler [here](https://github.com/nkutsche/xslt-package-handler#how-to-use). The following description is just a summary of the important points inclusive the project specific informations and adjustments. 

## Maven Settings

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

## Usage without Maven

TODO

## Saxon Setup

1. Check that all dependency jars are in your classpath. This includes the project jar (`xmlml-X.Y.Z.jar`) and those from the Package Manager (e.g. `xslt-pkg-manager100-2.0.0.jar`, ...). Usually Maven should manage this for you.
1. Add to your Saxon call the argument `-init:com.nkutsche.xslt.pkg.handler.PackageManager`. 

Sample:

```bash
java -cp $classpath net.sf.saxon.Transform -init:com.nkutsche.xslt.pkg.handler.PackageManager ...
```

## Package usage in XSLT.

Add to your Main stylesheet the following on top level:

```xml
<xsl:use-package name="http://www.nkutsche.com/xmlml" package-version="*"/>
```
