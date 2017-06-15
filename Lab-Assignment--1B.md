<p align="center"><b><u>KDM Assignment 1B</u></b></p><hr>
<b>Student id:</b>16231555<br>
<b>Class id:</b>11<br>
<b>Name:</b>Lakshmi Nikitha Kona<br><hr>
<h2><b><u>Task 1</u></b><br>

<b>Input</b><br>
a. The dog saw John in the park b. The little bear saw the fine fat trout in the rocky brook.<br>
<b>NLP Tasks:</b><br>
a. Part-of-speech (POS) tagger b. Named entity recognizer (NER) c. Co-reference resolution system<br><hr>
<b>a. The dog saw John in the park.</b><br>
<b>i)Part-of-speech (POS) tagger.</b><br>
The:DT, dog:NN, saw:VBD, John:NNP, in:IN, the:DT, park:NN, .:.<br>
<b>ii) Named entity recognizer (NER).</b><br>
John- PERSON.<BR>
<b>iii) Co-reference resolution system</b><br>
Dog--->John in the park<br><hr>
<b>b. The little bear saw the fine fat trout in the rocky brook.</b><br>
<b>i)Part-of-speech (POS) tagger.</b><br>
The:DT, little:JJ, bear:NN, saw:VBD, the:DT, fine:JJ, fat:JJ, trout:NNS, in:IN, the:DT, rocky:JJ, brook:NN, .:.<br>
<b>ii) Named entity recognizer (NER).</b><br>
None<br>
<b>iii) Co-reference resolution system</b><br>
The little bear--->trout.<br>
<hr>
<h2><b><u>Task 2</u></b><br>

Create a NLP project for the following tasks using CoreNLP.<br>
<h3><b><u>What is Core NLP??</u></b><br>

Stanford CoreNLP provides a set of natural language analysis tools. It can give the base forms of words, their parts of speech, whether they are names of companies, people, etc., normalize dates, times, and numeric quantities, mark up the structure of sentences in terms of phrases and word dependencies, indicate which noun phrases refer to the same entities, indicate sentiment, extract particular or open-class relations between entity mentions, get quotes people said, etc.<br>
<h3><b><u>Input DataSet</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/Dataset.PNG" width="650"/><br>
<h3><b><u>Program that performs the NLP tasks POS,NER,Coreferencing,Lemmatization</u></b><br>

The below program reads an input dataset and performs POS,NER,Coreferencing,Lemmatization.<br>
<h3><b><u>Parsing the Input</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/inputparsing.PNG" width="650"/><br>
<h3><b><u>Program</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/program%20annotation.PNG" width="650"/><br>
<h3><b><u>Sucessful Program Execution</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/program%20execution.PNG" width="650"/><br>
<h3><b><u>POS,NER,Lemmatization Output</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/output1.PNG" width="650"/><br>
<h3><b><u>Dependency Tree Output</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/dependency%20tree.PNG" width="650"/><br>
<h3><b><u>Coreferencing Output</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/coreferencing.PNG" width="650"/><br>
<h3><b><u>Program that performs Sentiment Analysis</u></b><br>
<h3><b><u>Parsing the Input</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/sentiment%20parsing.PNG" width="650"/><br>
<h3><b><u>Program</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/performing%20sentiment.PNG" width=650/><br>
<h3><b><u>Sentiment Output</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/senout1.PNG" width=650/><br><br>
<h3><b><u>Sentiment Class Output</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/senout2.png" width=650/><br><br>
<h2><b><u>Task3</u></b><br><br>

Create a simple question answering system as an extension of the dataset and tasks done in 2.<br>
<h3><b><u>Comaparing thr Dataset With NER</u></b><br><br>
The given dataset is compared with NER and based on the category they are saved in a string array.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Create a simple question answering system as an extension of the dataset and tasks done in (2-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/compareperson%2Cmisc.PNG" width=650/><br>
<h3><b><u>Performing POS on Questions</u></b><br>
Parts Of Speech is performed on the questions and they are stored as string.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/posques1.PNG" width=650/><br>
<h3><b><u>Comapring the POS and NER and Answerinhg</u></b><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/comparing%20ques%20and%20pos.PNG" width=650/><br>
<h3><b><u>Question1-What</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/comparing%20ques%20and%20pos.PNG" width=650/><br>
<h3><b><u>Question1</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/ques1%20ans.PNG" width=650/>
<h3><b><u>Question2-What</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/Ques2.PNG" width=650/><br>
<h3><b><u>Question3-Which</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/ques3.PNG" width=650/><br>
<h3><b><u>Question3-Which</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/ques3ans.PNG" width=650/><br>

























