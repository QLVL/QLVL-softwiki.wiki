#### FrequencyDict
##### Overview
`class FrequencyDict(freqDict=None, file_encoding='utf-8')`

Class for item frequency dictionary.  

A FrequencyDict object stores an item frequency dictionary processed from corpus.  
> Parameters:
> * **data** (_input data_) - data to initialize FrequencyDict. If data=None (default) an empty FrequencyDict is created. The data can be Python dict or pandas DataFrame.
> * **encoding** - string to specify the file encoding format of corpus files. If encoding='utf-8' (default), the corpus files will be processed on 'utf-8' format.
##### Examples
Create an FrequencyDict based on an item frequency dict with default file encoding 'utf-8'.
```python
>>> d = {'some': 1, 'thing': 2}
>>> freqDict = FrequencyDict(d)
```
FrequencyDict can perform same as the Python dict.
```python
>>> freqDict['boy'] = 3
>>> if 'boy' in freqDict: print("'boy' is in freqDict.")
```
Get the python dictionary of this item frequency dict.
```python
>>> d = freqDict.get_dict()
```
After you built an item (node/type/token) frequency dict in your script, you can save it to file and load again. The file is in json format, to be consistent with matrices format in typetoken model.
```python
>>> freqDict.save('./ex_corpus.tokfreq')
>>> tmpDict = FrequencyDict.load('./ex_corpus.tokfreq')
Show description of the item frequency dict.
```python
>>> freqDict.describe()
```
#### CollocDict
#### Manager
##### Overview
`class Manager(corpus_name=None, settings=None)`

Base Class for different kinds of manager classes.

> Parameters:
> * **corpus_name** (_corpus name_) - string to indicate the corpus name to deal with. If corpus_name=None (default), there is no specific corpus that this instance is created for.
> * **settings**
#### ItemFreqManager
##### Overview
`class ItemFreqManager(corpus_name=None, settings=None)`

Class for calculating item frequency list.

> Parameters:
> * **corpus_name**
> * **settings**
> * **itemFreqDict** (FrequencyDict object)

##### Methods
`make_item_freq(fnames=None, prog_bar=True)`

