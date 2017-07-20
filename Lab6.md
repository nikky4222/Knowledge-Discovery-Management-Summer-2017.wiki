<p align="center"><b><u>KDM Assignment 6</u></b></p><hr>
<b>Student id:</b>16231555<br>
<b>Class id:</b>11<br>
<b>Name:</b>Lakshmi Nikitha Kona<br><hr>
<br>
<h2><b><u>Task 1</u></b><br></h2><br>

Complete the family Ontology as explained in tutorial in the following manner.<br>
<h2><b><u>What is Protega?</u></b><br></h2><br>

A free, open-source ontology editor and framework for building intelligent systems
Protégé is supported by a strong community of academic, government, and corporate users, who use Protégé to build knowledge-based solutions in areas as diverse as biomedicine, e-commerce, and organizational modeling.<br>
<h3><b><u>Creating Classes</u></b><br></h3><br>
In the below screenshot I have create a couple of classes.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/step1.PNG" width=650/><br>
<h3><b><u>Ontology Representation</u></b><br></h3><br><br>
Based on the classes created the Ontology looks like the below diagram
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/step2.PNG" width=650/><br>
<h3><b><u>Creating SubClasses</u></b><br></h3><br>
Based on the classes I have created a couple of subclasses.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/step3.PNG" width=650/><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/subclasses.PNG" width=650/>
<h3><b><u>Ontology Representation</u></b><br></h3><br>
Based on the classes created the Ontology looks like the below diagram.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/step4.PNG" width=650/>
<h3><b><u>Creating Object Properties</u></b><br></h3><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/obj.PNG" width=650/><br>
<h3><b><u>Ontology Representation</u></b><br></h3><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/objop.PNG" width=650/>
<h3><b><u>Individulas</u></b><br></h3><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/ind.PNG" width=650/><br>
<h3><b><u>Ontology Representation</u></b><br></h3><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/indop.PNG" width=650/><br>
<h3><b><u>Quering the Ontology</u></b><br></h3><br><br>
Based on the above created ontology queries are execute to get the appropriate answers.The below queires are written in Spark SQL.<br>
<h3><b><u>What is Spark SQL?</u></b><br></h3><br>
Spark SQL is a Spark module for structured data processing. Unlike the basic Spark RDD API, the interfaces provided by Spark SQL provide Spark with more information about the structure of both the data and the computation being performed.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/Capture.PNG" width=650/><br>
<h3><b><u>Query 1</u></b><br></h3><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/que1.PNG" width=650/><br>
<h3><b><u>Query 2</u></b><br></h3><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/que2.PNG" width=650/><br>
<h3><b><u>Query 3</u></b><br></h3><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/que3.PNG" width=650/><br>
<h3><b><u>Query 4</u></b><br></h3><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/que4.PNG" width=650/><br>
<h2><b><u>Task 2</u></b><br></h2><br>
Design your own ontology (classes, hierarchy, object and data properties) based one of categories from 
<h3><b><u>WikiRef Dataset</u></b><br></h><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/dataset.PNG" width=650/><br>
<h3><b><u>Triplet Extraction</u></b><br></h><br>

The above program is sent to OpenIE and triplets are extracted.Based on the triplet extarction the classes,the subclasses and relationships are identified.<br>
<h3><b><u>Program</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/tripletprogram.PNG" width=650/><br>
<h3><b><u>Output</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/tripketop.PNG" width=650/><br>
<h3><b><u>Ontology Program</u></b><br></h><br>

The below program takes the classes,subclasses,relationships from the textfile and the owl file is created.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/ont%20program.PNG" width=650/><br>
<h3><b><u>Succesful Program Execution</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/attachments/intfinal.JPG" width=650/>
<h3><b><u>Classes</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/attachments/n1.JPG" width=650/><br><br>
<h3><b><u>Object Properties</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/attachments/n2.JPG" width=650/><br>
<h3><b><u>Query1</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/attachments/q1.JPG" width=650/><br> 
<h3><b><u>Query2</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/attachments/q3.JPG" width=650/><br>
 <h3><b><u>Query3</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/attachments/q5.JPG" width=650/><br> 
<h3><b><u>Query4</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/attachments/q8.JPG" width=650/><br> 
<h3><b><u>Query5</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/attachments/q9.JPG" width=650/><br> 
<h3><b><u>Ontology Representation</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/ontt.PNG" width=650/>
<h3><b><u>Yahoo Dataset</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/yahoodata.PNG" width=650/><br>
<h3><b><u>Yahoo Triplet</u></b><br></h><br>

Based on the above program triplets are generated via openie.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/yahootrip.PNG" width=650/><br>
<h3><b><u>Query 1</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/attachments%20(3)/y1.JPG" width=650/><br>
<h3><b><u>Query 2</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/attachments%20(3)/y2.JPG" width=650/><br>
<h3><b><u>Query 3</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/attachments%20(3)/y3.JPG" width=650/><br>
<h3><b><u>Query 4</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/attachments%20(3)/y4.JPG" width=650/><br>
<h3><b><u>Query 5</u></b><br></h><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab6-KnowledgeGraph-Ontology/Documentation/attachments%20(3)/y5.JPG" width=650/><br>































