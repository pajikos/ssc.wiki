**1. Adding the library in to your project**

Download or build your own jar file and import into your maven repository:
`mvn install:install-file -Dfile=C:\path\to\file\selenium-screenshot-comparator-0.1.jar -DgroupId=cz.vse.kit.ssc -DartifactId=selenium-screenshot-comparator -Dversion=0.1 -DpomFile=C:\path\to\file\selenium-screenshot-comparator-0.1.pom -Dpackaging=jar`

Add project dependency into project pom.xml file:
`<dependency>  	
<groupId>cz.vse.kit.ssc</groupId>
<artifactId>selenium-screenshot-comparator</artifactId>
<version>0.1-SNAPSHOT</version>
<scope>test</scope>
</dependency>`

**2. Installation ImageMagick**

For using comparator capabilities, you need to install ImageMagick into your operation system. You can download installation file from official project page [ImageMagick Binary Releases](http://www.imagemagick.org/script/binary-releases.php).