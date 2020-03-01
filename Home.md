# Welcome to the AI-NLP wiki!

> Here we will discuss various underlying concepts that are used to analyze text
> and build NLP applications. This will enable us to understand how to extract meaningful
> information from the given text data. We will use a Python package called Natural
> Language Toolkit (NLTK) to build these applications. Make sure that you install this before
> you proceed. You can install it by running the following command on your Terminal:

``$ pip3 install nltk

In order to access all the datasets provided by NLTK, we need to download it. Open up a Python shell by typing the following on your Terminal:

``$ python3

We are now inside the Python shell. Type the following to download the data:

`>>> import nltk`
`>>> nltk.download()`

Use a package called gensim. It's a robust semantic modeling library that's useful for many applications. You can install it by running the following command on your Terminal:

``$ pip3 install gensim

Another package needed called pattern for gensim to function properly. Install it by running the following command on your Terminal:

``$ pip3 install pattern

Now we can do the various processes in NLP starting from Tokenization to topic modeling. The sample programs to implement them are given in codes.  

* Program 1) tokenizer.py   - tokenizing text data
* Program 2) stemmer.py     - Converting words to their base forms using stemming
                              **(the program when modified to take tokens from file does not produce stems properly)



