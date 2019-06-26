1. 
> `ModuleNotFoundError: No module named 'gingerit'`
> `ModuleNotFoundError: No module named 'grammarbot'`

* Do 'file' -> 'add folder to workspace'
* pip3 install --user --upgrade pip

> (Python37) Olivias-MBP:LST oliviashi$ pip install pandas
> Traceback (most recent call last):
>   File "/usr/local/bin/pip", line 6, in <module>
>     from pip._internal import main
> ImportError: No module named pip._internal


***

***

`2. ModuleNotFoundError: No module named 'pandas'`
* -> try to download virtue environment
(Python37) Olivias-MBP:python oliviashi$ source ./venv/bin/activate 
       permision denied??? 
* ->close Anaconda and reopen
       yay I'm in (venv) (Python37) now!!
* ->but why did I have to install pandas again? Also I can't successfully install pandas... 
> (venv) (Python37) Olivias-MBP:SenSpePre oliviashi$ which python
> /Users/oliviashi/Documents/software/python/SenSpePre/venv/bin/python
> (venv) (Python37) Olivias-MBP:SenSpePre oliviashi$ which pip
> /Users/oliviashi/Documents/software/python/SenSpePre/venv/bin/pip
* ->do pip install tensorflow, not pip3 install... pip install pandas 