Spam Detection with Machine Learning

Oasis Infobyte Internship, Data Science Track, Task 4

By Janci Kumari

About this project

I built a Natural Language Processing model that separates spam messages from normal (ham) messages.

Dataset

I used the SMS Spam Collection dataset. It has 5,572 text messages, of which 4,825 are ham and 747 are spam. The classes are imbalanced, so accuracy alone is not enough to judge a model and I also used precision, recall and F1-score.

Tools used

Python, pandas, numpy, matplotlib, seaborn, scikit-learn, NLTK, wordcloud and Jupyter Notebook (Google Colab).

What I did

First I loaded the data and checked the class distribution (counts and percentages).

Then I cleaned the text: lowercase conversion, punctuation and number removal, stopword removal and stemming.

I made word clouds of the most frequent words in spam and ham messages.

After that I split the data 80/20 and converted the text into numbers using TF-IDF. The vectorizer was fitted on the training data only, so no test data leaked into the model.

I trained two classifiers: Multinomial Naive Bayes and Logistic Regression

I evaluated both with accuracy, precision, recall, F1-score and confusion matrices.

I also explained in the notebook why recall is important for spam detection: a low recall means many spam messages reach the inbox.

Results

The full evaluation of both models, with confusion matrices and the comparison table, is in the notebook.

Files in this folder

Task4_Spam_Detection.ipynb is the full notebook with code, outputs and explanations.

How to run

Open the notebook in Google Colab and run all the cells. The dataset is loaded from the internet, so no download is needed.
