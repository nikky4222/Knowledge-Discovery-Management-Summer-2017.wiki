<p align="center"><b><u>KDM Assignment 4</u></b></p><hr>
<b>Student id:</b>16231555<br>
<b>Class id:</b>11<br>
<b>Name:</b>Lakshmi Nikitha Kona<br><hr>
<h2><b><u>Task 1</u></b><br>

Write a simple spark program to read a dataset and do the following tasks<br>
<h3><b><u>Extract Triplets using OpenIE</u></b><br>
<h3><b><u>What is Open IE</u></b><br>

Open information extraction (open IE) refers to the extraction of relation tuples, typically binary relations, from plain text. The central difference is that the schema for these relations does not need to be specified in advance; typically the relation name is just the text linking two arguments. For example, Barack Obama was born in Hawaii would create a triple (Barack Obama; was born in; Hawaii), corresponding to the open domain relation was-born-in(Barack-Obama, Hawaii)<br>
<h3><b><u>OpenIE Scala Program</u></b><br>

In the given program the dataset is taken as an input and triplet extractions is done.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/openiescala.PNG" width=650/><br>
<h3><b><u>OpenIE Java Program</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/openijava.PNG" width=650/><br>
<h3><b><u>OpenIE Output</u></b><br>

The given screenshots shows the triplet extraction.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/openieoutput.PNG" width=650/><br>
<h3><b><u>Extract Semantic Meaning using ConceptNet</u></b><br>
<h3><b><u>What is ConceptNet?</u></b><br>

ConceptNet is a freely-available semantic network, designed to help computers understand the meanings of words that people use.ConceptNet originated from the crowdsourcing project Open Mind Common Sense, which was launched in 1999 at the MIT Media Lab. It has since grown to include knowledge from other crowdsourced resources, expert-created resources, and games with a purpose.<br>
<h3><b><u>ConceptNet Program</u></b><br>

In the given program we are performing a rest call to get the relationship and the object to get the appropriate results.<br>
<b>Object</b> :Pizza<br>
<b>Relationship</b> :UsedFor<br>

<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/concept.PNG" width="650"/><br>
<h3><b><u>ConceptNet Output</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/conceptans1.PNG" width=650/><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/conceptans2.PNG" width=650/><br>
<h3><b><u>Extract Synonyms using WordNet</u></b><br>
<h3><b><u>What is Wordnet??</u></b><br>

WordNet® is a large lexical database of English. Nouns, verbs, adjectives and adverbs are grouped into sets of cognitive synonyms (synsets), each expressing a distinct concept. Synsets are interlinked by means of conceptual-semantic and lexical relations. The resulting network of meaningfully related words and concepts can be navigated with the browser. WordNet is also freely and publicly available for download. WordNet's structure makes it a useful tool for computational linguistics and natural language processing.<br>
<h3><b><u>Wordnet Program</u></b><br>

In the given program a word is given and the corresponding synonyms are given as output.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/wordnet.PNG" width="650"/><br>
<h3><b><u>Wordnet Output</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/wordnetop1.PNG" width="650"/><br>
<h3><b><u>Group the Data into LDA in below given pipeline and compare results</u></b><br>

<h3><b><u>What is LDA?</u></b><br>

In natural language processing, latent Dirichlet allocation (LDA) is a generative statistical model that allows sets of observations to be explained by unobserved groups that explain why some parts of the data are similar.<br>
<h3><b><u>LDA=>TF</u></b><br>

In the given program the LDA is performed on the given dataset.<br>
<h3><b><u>LDA Program</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/lda-tf1.PNG" width=650/><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/lda-tf2.PNG" width=650/><br>
<h3><b><u>LDA Program Output</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/lda_tf%20output.PNG" width=650/><br>
<h3><b><u>LDA=>NLP</u></b><br>

In the given program the LDA is performed on the given dataset after performing the Lemmatization using NLP core operations.<br>
<h3><b><u>LDA Program</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/lda-nlp1.PNG" width=650/><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/lda-nlp2.PNG" width=650/><br>
<h3><b><u>LDA Program Output</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/lda_nlp_output.PNG" width=650/><br>
<h3><b><u>LDA=>NLP=>Stopword</u></b><br>

In the given program the LDA is performed on the given dataset by firstly performing the lemmatization using NLP,then stop words detection and then performing tf.<br>
<h3><b><u>LDA Program</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/lda-nlp-stop1.PNG" width=650/><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/lda-nlp-stop2.PNG" width=650/><br>
<h3><b><u>LDA Program Output</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/lda_nlp_stop_output.PNG" width=650/><br>
<h3><b><u>LDA=>NLP=>Stopword=>LDA</u></b><br>

In the given program the LDA is performed on the given dataset by firstly performing the lemmatization using NLP,then stop words detection and then performing tfidf.<br>
<h3><b><u>LDA Program</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/ldatfidf1.PNG" width=650/><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/ldatfidf2.PNG" width=650/><br>
<h3><b><u>LDA Program Output</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/ldatfidfout.PNG" width=650/><br>
<h3><b><u>Comparing Results</u></b><br><br>

The observations made by me based on the different combinations of LDA is while performing LDA with dataset,by performing lemmatization,and stop word detection we performed TF instead of TFIDF hence as a results some of the categories in a given topic are scattered in different groups.Its similar to kmeans clustering where  based on the k size and the number of iterations we get better results where similar elements are there in each group.While performing LDA with TFIDF we see better results.<br>
<h2><b><u>Task 2</u></b><br>

Create a simple question answering system as an extension of the dataset.
<h3><b><u>Question-1-Using ConceptNet</u></b><br>

Based on the user input both the object and relationship are taken and output is generated
<h3><b><u>Program</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/QA%20conceptnet.PNG" width=650/>
<h3><b><u>Output</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/conceptans1.PNG" width=650/><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/conceptans2.PNG" width=650/><br>
<h3><b><u>Question-2-Using Wordnet</u></b><br>

The user is prompted to enter the synonym he wants to know and the corresponding output is generated.<br>
<h3><b><u>Program</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/QA%20wordnet.PNG" width=650/><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/QA%20wordnet1.1.PNG" width=650/><br>
<h3><b><u>Output</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/qawordnetans.PNG" width=650/><br>
<h2><b><u>Question-3-Using Openie</u></b><br>

In the given program the triplets are extgracted and output is generated.<br>
<h3><b><u>Program</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/openie%20question.PNG" width=650/><br>
<h3><b><u>Output</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab%204-Openie-ConceptNet-WordNet-LDA/Documentation/openqaans.PNG" width=650/>


































