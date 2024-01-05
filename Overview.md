<p>
ADDTopic is a jar application that will take a XML file as input and generate another XML file as output using a taxonomy mapping file.
</p>
<p>
<b>command for setup and running this application:</b><br>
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
 [https://ibfd.atlassian.net/browse/CDEV-39](https://ibfd.atlassian.net/browse/CDEV-39)
</p>
<p>Different types of XML files needs different types of changes</p>