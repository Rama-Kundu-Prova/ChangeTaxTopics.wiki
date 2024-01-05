<p>
ADDTopic is a jar application that will take a XML file as input and generate another XML file as output using a taxonomy mapping file.
</p>
<p>
<h3>command for setup and running this application:</h3>
clone from git<br>
cd to project directory<br>
run mvn clean install<br>
For windows run:<br>
java -jar target/addtopics-bin/addtopics.jar -src <input_dir> -output <output_dir> -change-taxtopics
</p>
<p>
<b>input_dir</b> : It is the directory craeted by user where input xml files exists.<br>
<b>output_dir</b> : It is the directory created by user where output xml files will be generated.
</p>
<p>
Some XML files can be found here:
 https://ibfd.atlassian.net/browse/CDEV-39
</p>

<h3>Taxonomy mapping</h3>

<p>It gives directions about the changes. It can be found in the src/xsl folder in the project.</p>
<h3>Different files and changes</h3>
<p>Different types of XML files needs different types of changes. For example: XML with taxtopics, XML with topics (TNS), meta xml, Outline files, publications.xml, WTL-taxonomy, IRS taxonomy.
</p>