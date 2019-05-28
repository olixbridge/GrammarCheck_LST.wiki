````
***

***

***
Welcome to the GrammarCheck_LST wiki!

I learned that for Mac, it's useless to try to uninstall Python 2.7. I tried to go to "Macintosh HD -> Library" and drug the file named "python" to my trash can and "empty trash" but it didn't work.

There are envirn1, envirn2, and a lot of times it's confusing where did I download my files. A lot of time I try to use pip download but it goes into python 2.7, that is because the default for Anaconda Base is 2.7. That's why Virtue Environment is so important.

I also learned that pip3 and pip is not the same. pip3 is for python3 version but somehow pip still works when I'm running my python 3.7.


Here is the steps to download tensorflow: 

1.This article is a documentation of Anaconda and it talks about how to create virtue environment:  https://docs.anaconda.com/anaconda/navigator/tutorials/create-python35-environment/

2.This is the link for downloading tensorflow: 
https://pypi.org/project/tensorflow/

3.Then type those in Terminal (For me, it's Anaconda - VS Code)
(Python37) Olivias-MBP:python oliviashi$ sudo pip3 install -U virtualenv
(Python37) Olivias-MBP:python oliviashi$ virtualenv --system-site-packages -p python3 ./venv
(Python37) Olivias-MBP:python oliviashi$ source ./venv/bin/activate

4.Download Tensorflow
(venv) (Python37) Olivias-MBP:python oliviashi$ pip install tensorflow