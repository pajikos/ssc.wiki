**1. Adding the library in to your project**

Download or build your own jar file and import into your maven repository:
`mvn install:install-file -Dfile=C:\path\to\file\selenium-screenshot-comparator-0.1.jar -DgroupId=cz.vse.kit.ssc -DartifactId=selenium-screenshot-comparator -Dversion=0.1 -DpomFile=C:\path\to\file\selenium-screenshot-comparator-0.1.pom -Dpackaging=jar`

Build folder contains two subfolders: build containing im4java library ([im4java web page](http://im4java.sourceforge.net/)), because this utility library is not available in any public Maven repository. If you want to add your own im4java jar into your Maven, download build from folder without_im4java. In most cases the build containing im4java will be sufficient.

Add project dependency into project pom.xml file:
`<dependency>  	
<groupId>cz.vse.kit.ssc</groupId>
<artifactId>selenium-screenshot-comparator</artifactId>
<version>0.1-SNAPSHOT</version>
<scope>test</scope>
</dependency>`

**2. Installation ImageMagick**

For using comparator capabilities, you need to install ImageMagick into your operation system. You can download installation file from official project page [ImageMagick Binary Releases](http://www.imagemagick.org/script/binary-releases.php). It is available for  Unix, Mac OS X, iOS, Windows.

**3. Adding PATH into your system enviroment**

The library need to know, how to run ImageMagick, so you need to set enviroment variable with name **IM4JAVA_TOOLPATH** with value as path to your ImageMagick installation folder, for example C:\Program Files\ImageMagick-6.8.0-Q16.

If you can not set this variable, you can set the path in source code:
`String myPath="C:\\Programs\\ImageMagick";
ProcessStarter.setGlobalSearchPath(myPath);`