<p align="center"><b><u>KDM Assignment 3</u></b></p><hr>
<b>Student id:</b>16231555<br>
<b>Class id:</b>11<br>
<b>Name:</b>Lakshmi Nikitha Kona<br><hr>
<h2><b><u>Task 1</u></b><br>

Generate the output (changes or transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.<br>
<h3><b><u>Find out the top TF-IDF words for the above input.</u></b><br>

(John.,2.45),(started,2.35),(in,2.15(a,2.11),(fat,2.05),(saw,2.0),(rocky,1.99.0),(fish,1.87.0)(park.,1.85)(,1.8)<br>
(caught,1.65),(little,1.55),(The,1.50),(the,1.40),(brook.,1.37),(bear,1.30),(chasing,1.28),(brook,1.25)<br>
(John,1.20),(dog,1.88),(trout,1.75),(fine,1.70)<br>
<h3><b><u>Find out the top TF-IDF words for the lemmatized input.</u></b><br>

(start,1.99),(in,1.98),(a,1.80),(fat,1.75),(see,1.70),(rocky,1.65),(fish,1.60),(park,1.55),(catch,1.50)<br>
(little,1.46),(the,1.40),(bear,1.38),(brook,1.35),(John,1.30),(dog,1.29),(trout,1.25),(fine,1.20)<br>
(chase,1.10),(.,1.0)<br>
<h3><b><u>Find out the top TF-IDF words for the n-gram based input.</u></b><br>

(John.,2.35)(started,2.25)(in,2.15(a,2.10)(fat,2.05)(saw,2.0)(rocky,1.89.0)(fish,1.80)(park.,1.75)(,1.68)<br>
(caught,1.55)(little,1.45)(The,1.40)(the,1.30)(brook.,1.27)(bear,1.20)(chasing,1.18)(brook,1.15)<br>
(John,1.10),(dog,1.05)(trout,1.00)(fine,0.98)<br>
<h3><b><u>Map Reduce</u></b><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/IMG_2498.JPG" width=650/><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/IMG_2499.JPG" width=650/><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/IMG_2500.JPG" width=650/><br><br>
<h2><b><u>Task 2</u></b><br>

Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words.<br>
<h3><b><u>What is TF-IDF??</u></b><br>

In information retrieval, tf–idf, short for term frequency–inverse document frequency, is a numerical statistic that is intended to reflect how important a word is to a document in a collection or corpus.<br>
<h3><b><u>What is WordeVec??</u></b><br>

Word2vec is a two-layer neural net that processes text. Its input is a text corpus and its output is a set of vectors: feature vectors for words in that corpus. While Word2vec is not a deep neural network, it turns text into a numerical form that deep nets can understand.<br>
<h3><b><u>Try Without NLP</u></b><br>

Taken a given dataset.Found the highest frequency words using TFIF and passed those to W2Vec by finding the cosine similarity and writing to a file writer.<br>
<h3><b><u>Finding TFIDF</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/tfqdfprogram.PNG" width=650/><br>
<h3><b><u> TFIDF Words</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/topidf%20words.PNG" width=650/><br>
<h3><b><u> W2Vec Program</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/w2vec%20program.PNG" width=650/><br>
<h3><b><u>Finding Synonyms for W2Vec</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/w2vec%20synonym.PNG" width=650/><br>
<h3><b><u>Try With Lemmatization</u></b><br><br>

Instead of directectly parsing the dataset,the given data is lemmatized and then passed to TF-IDF and then w2vec are performed.<br>
<h3><b><u>TFID With Lemmatization</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/lemmattfidf.PNG" width=650/><br>
<h3><b><u>Lemmatized Words</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/lemmaanswe.PNG" width=650/><br>
<h3><b><u>W2Vec For Lemmatized Words</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/lemmatiw2vec.PNG" width=650/><br>
<h3><b><u>W2Vec Output Using Lemmatized TFIDF Words</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/lemmaw2vec2.PNG" width=650/><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/lemmw2vec1.PNG" width=650/><br>
<h3><b><u>What is Ngram?</u></b><br>

In the fields of computational linguistics and probability, an n-gram is a contiguous sequence of n items from a given sequence of text or speech. The items can be phonemes, syllables, letters, words or base pairs according to the application. The n-grams typically are collected from a text or speech corpus. When the items are words, n-grams may also be called shingles<br>
<h3><b><u>Try With NGRAM</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/ngram.PNG" width=650/><br>
<h3><b><u>Ngram TFIDF Words</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/ngramout1.PNG" width=650/>
<h3><b><u>Finding W2Vec with TFIDF Words</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/ngramw2vec1.PNG" width=650/><br>
<h3><b><u>Comparing the Results</u></b><br><br>

When performing the same task withoutNLP,With NLP and ngram our system couldn't find the synonyms or the vocabulary in the dataset.The below screenshots depicts all of the comparsions.<br>
<h3><b><u>With NLP Approach</u></b><br>

With the NLP approach the model isn't able to find the w2vec synonyms for word  <b>Machine</b>.
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/w2vec1%20synonym.PNG" width=650/><br>
<h3><b><u>With Lemmatized Approach</u></b><br>

In lemmatized Approach our model isn't able to find the synonym for word <b>Fear</b>.But its able to find for word <b>Machine</b>.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/lemmaw2vec2.PNG" width=650/><br>
<h3><b><u>With NGRAM(n=2)</u></b><br>

With the present model when n=2 its very tough for the existing model to find the synomys.It can hardly find the synonyms from the vocabulary.<br>
<h2><b><u> Task 3</u></b><br>
<h3><b><u> QA system</u></b><br>

Based on the given dataset a simple QA system is built which answers the questions using NLP operations,TF-IDF,Ngram,W2Vec.<br>
<h3><b><u> Question1</u></b><br>

The first question displays the trending words in the given dataset.<br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/ques1.PNG" width=650/><br>
<h3><b><u>Answer</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/ques1.1.PNG" width=650/><br><br>
<h3><b><u>Question2 & Answer</u></b><br><br>

The given question answer the missing word to a given part of the word using ngram approach.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/ques2.2.PNG" width=650/><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/ques2.PNG" width=650/>



















