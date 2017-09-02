## Welcome to the Cassandra wiki!
### I tell you how to install it and use it properly

* First, install python3 link:https://www.python.org/downloads/(here)
* Then install pip3 
`sudo apt-get install python3-pip`
* install numpy dependency
`sudo pip3 install numpy`
## Use the programm:
* Open the parameters file in  stuff/parameters
* Start_word : the word with which the book will start
* Nb_Word : the total number of words in the book
* Proba_tab : The probability of a tabulation being created after a dot
* type : the type of text (book/poesy). For now, only book is supported
* language : (english), for now this is the only language

then run the file test.py
`python3 test.py`

and after that, run bookgenerator
`python3 bookgenerator`