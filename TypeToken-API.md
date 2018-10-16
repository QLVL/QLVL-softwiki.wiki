## Table of Content
* [FrequencyDict](#frequencydict)
* [CollocDict](#collocdict)

### FrequencyDict
#### Overview
`class FrequencyDict(data=None, encoding='utf-8')`  
Class for item frequency dictionary.  
A FrequencyDict stores an item frequency dictionary processed from corpus.  
> Parameters:
> * **data** (_input data_) - data to initialize FrequencyDict. If data=None (default) an empty FrequencyDict is created. The data can be dict or pandas.DataFrame. If the passed data is dict, FrequencyDict will be directly generated based on this dict. If the passed freqDict is pandas.DataFrame, FrequencyDict will use this dataframe to generate a frequency dict.
> * **encoding** - string to specify the file encoding format of corpus files. If file_encoding='utf-8' (default), the corpus files will be processed on 'utf-8' format.

#### Examples
Create an FrequencyDict based on an item frequency dict with default file encoding 'utf-8'.
```python
>>> d = {'some': 1, 'thing': 2}
>>> freqDict = FrequencyDict(d)
```
FrequencyDict can perform same as the Python dict.
```python
>>> if 'boy' in freqDict: print("'boy' is in freqDict.")
```
Get the python dictionary of this item frequency dict.
```python
>>> d = freqDict.get_dict()
```
After you built an item (node/type/token) frequency dict in your script, you can save it to file. The default file format is _json_.
```python
>>> freqDict.save('./ex_corpus.tokfreq')
```

### CollocDict  
`class CollocDict(data=None, encoding='utf-8', order='freq')`  
Class for word dict (row dict) and context dict (column dict)
CollocDict is a subclass of FrequencyDict.
It has two attributes: freq_dict (inherited from FrequencyDict) and item2id (item to id mapping built on freq_dict).
> Parameters:
> * **data** (_input dict_) - dict to initialize FrequencyDict.
> * **encoding** - string to specify the file encoding format of corpus files.  

`reorder(order='freq', reverse=False)` method reorders the CollocDict object based on the passing _order_.  
```python
>>> collocDict.reorder(order='alpha', reverse=True)
>>> collocDict.order
```

`equal(targetDict)` method compares two CollocDict objects and returns a boolean value. If the frequency dicts (attribute _freq_dict_) of them are the same, return _True_, else return _False_.  
```python
>>> collocDict.equal(targetDict)
```

### Manager
#### Overview
`class Manager(corpus_name=None, settings=None)`  
Base Class for different kinds of manager classes.    
> Parameters:
> * **corpus_name** (_corpus name_) - string to indicate the corpus name to deal with. If corpus_name=None (default), there is no specific corpus that this instance is created for.
> * **settings**
### ItemFreqManager
`class ItemFreqManager(corpus_name=None, settings=None)`  
Class for making item frequency list.    
> Parameters:
> * **corpus_name** (_corpus name_) - string to indicate the corpus name to deal with. If corpus_name=None (default), there is no specific corpus that this instance is created for.
> * **settings**
#### Examples
__make_item_freq__(fnames=None, form='word', prog_bar=True)  
Make a list of all items that occurred in the corpus and write to file in json format.
If provided with a file consisting selected file names of the corpus, then only the selected files of the corpus will be processed.  
```python
>>> ifman = ItemFreqManager(corpus_name, settings)
>>> fnames = "/path/to/ex_corpus.fnames"
>>> freqDict = ifman.make_item_freq(fnames=fnames, form='node', prog_bar=False)
```
Otherwise, all files of the corpus will be processed. The return value is an object of FrequencyDict.
```python
>>> ifman = ItemFreqManager(corpus_name, settings)
>>> freqDict = ifman.make_item_freq(form='node', prog_bar=False)
```
### ColFreqManager
`class ItemFreqManager(corpus_name=None, settings=None)`  
The objects of this class could be used for making collocation frequency matrix.  
> Attributes:
> * **matrix** - dict of dict  
> * **wordDict** - CollocDict  
> * **contextDict** - CollocDict  

### MatrixManager
#### Overview
`class MatrixManager(corpusName, settings)`

| Methods | Description |
| ------- | ----------- |
| MatrixManager.compute_pmi(freqMX) | compute pmi matrix based on frequency matrix |
| MatrixManager.compute_cosine(pmiMX) | compute cosine matrix based on pmi matrix |
| MatrixManager.compute_simrank(cosMX) | compute similarity rank matrix based on cosine matrix |

### TokVecManager
`class TokVecManager(corpus_name, settings)`  
> Attributes:
> * **typeDict**  
> * **tokenDict**  
> * **featureDict**    

### Matrix - Encapsulation Matrix Class
#### Overview
`class Matrix(corpusName, settings, matrix=None, rowDict=None, colDict=None, fmt=None)`  
Class for scipy sparse matrix or numpy matrix.    
> Parameters:
> * **rowDict** (_input row str to id dict_) - dict for row str to id. The rowDict can be CollocDict, Python dict or filename of dict. If the passed rowDict is CollocDict or Python dict, rowDict will be directly generated based on this dict. If the passed freqDict is str, FrequencyDict will use this str as the filename of a frequency dict, based on which will the rowDict be generated.
> * **colDict** (_input col str to id dict_) - dict for col str to id. Similar to rowDict.
> * **fmt** - format of matrix. The value could be 'freq', 'pmi', 'cos', and 'simrank'. The default is 'freq'.

| Methods | Description |
| ------- | ----------- |
| Matrix.\_\_init\_\_(\[data\]) | Initialize a matrix with different matrix formats or Python dict. |
| Matrix.buildMatrixFromDict(dictMX) | Build matrix form dict |
| Matrix.getMatrix() | Get the matrix (scipy sparse matrix) |
| Matrix.synchronize_order(item2id, axis) | Sorts the row or column order of self such that it matches the given matrix. |
| Matrix.reorder(axis, order) | Reorder the matrix |
| Matrix.dot(matirx) | Matrix multiplication |
| Matrix.log() | Compute ln(x) element-wise |
| Matrix.plog() | Compute positive ln(x) elemnt-wise |
| Matrix.log1p() | Compute ln(1+x) elemnt-wise |
| Matrix.expm1() | Compute exp(x-1) element-wise |
| Matrix.power(n) | Compute the element-wise power |
| Matrix.negate() | Negation of all non-zero matrix values |
| Matrix.transpose() | Compute the transpose of a matrix |
| Matrix.svd(k, ascending) | Compute the first k singular value decomposition vectors |
| Matrix.print_matrix(n\_rows, n\_cols) | Print n\_rows and n\_cols of the matrix |



#### Methods
`Matrix.buildMatrixFromDict(dictMX)`
Build a matrix from Python dict of matrix.
> Parameters:
> * **dictMX** (_input Python dict_) - This input dict use str as key. So when build the matrix, we need the rowDict and colDict to get the id of row string or column string.

#### Examples
Build a sparse matrix with Python dict.
```python
>>> mx = Matrix(rowDict=rowd, colDict=cold)
>>> d = defaultdict(lambda : defaultdict(int))
>>> row1 = {'some': 1, 'thing': 2}
>>> row2 = {'some': 0, 'thing': 1}
>>> d['some'] = row1
>>> d['thing'] = row2
>>> mx.buildMatrixFromDict(d)
```
#### Notes
A hashable object is one that can be used as a key in a Python dictionary. This includes strings, numbers, tuples of strings and numbers, etc.
### WCMatrix - Encapsulated Word-Context Matrix Class
#### Overview
`class WCMatrix(corpus_name, settings, matrix=None, wordDict=None, contextDict=None, fmt='NAN')`  
Class for word-context matrix, inherited from SparseMatrix. The real matrix data is saved as scipy sparse matrix.  
> Parameters:
> * **wordDict** (_input word CollocDict object_) - CollocDict object for row. The passed wordDict should be an object of CollocDict. So before creating an object of WCMatrix, create the proper row CollocDict object for it. Mostly one should be created by loading the CollocDict object from a file (referring to CollocDict.load() method).
> * **contextDict** (_input context CollocDict object_) - CollocDict object for column. Similar to contextDict.
> * **fmt** - format of matrix. The value could be 'freq', 'pmi' (or other association measures later). The default is 'NAN'.
#### Examples
`save(filename=None)`  
This method saves matrix to file in json format. If the filename parameter is provided, the matrix will be saved in this filename. Otherwise, a default filename will be generated. The default filename has such form: "/path/to/output/{_corpus name_}.wcmx.{_matrix format_}.json".  
```python
>>> freqMTX.save()
Saving matrix to file:
/path/to/output/BrownNouns.wcmx.freq.json
>>> filename = "/another/path/BrownNouns-else.wcmx.freq.json"
>>> freqMTX.save(filename=filename)
Saving matrix to file:
/another/path/BrownNouns-else.wcmx.freq.json
```
`load(filename, encoding='utf-8', fmt='NAN')`  
This method loads matrix from file in json format. Except for the filename, please provide the encoding format of the json file, and the _fmt_ of the matrix.  
```python
>>> from typetoken.Matrix import WCMatrix
>>> filename = "/path/to/output/BrownNouns.wcmx.freq.json"
>>> freqMTX = WCMatrix.load(filename, fmt='freq')
```
### WWMatrix - Encapsulated Word-Word Matrix Class
#### Overview
`class WWMatrix(corpus_name, settings, matrix=None, wordDict=None, fmt='NAN')`  
Class for word-word matrix, inherited from SquareMatrix. The real matrix data is saved as numpy.ndarray.  
> Parameters:
> * **wordDict** (_input word CollocDict object_) - CollocDict object for row. The passed wordDict should be an object of CollocDict. So before creating an object of WCMatrix, create the proper row CollocDict object for it. Mostly one should be created by loading the CollocDict object from a file (referring to CollocDict.load() method).
> * **fmt** - format of matrix. The value could be 'freq', 'pmi' (or other association measures later). The default is 'NAN'.
#### Examples
`save(filename=None)`  
This method saves matrix to two files. One for the meta data of the matrix and one for the real matrix data (numpy.ndarray). If the filename parameter is provided, meta filename and numpy filename will be generated based on this filename. So the user provided filename should not have file extension. Otherwise, two default filenames will be generated. The default filenames has such form: "/path/to/output/{_corpus name_}.wwmx.{_matrix format_}.{meta or npy}".  
```python
>>> cosMTX.save()
Saving matrix to file:
/path/to/output/BrownNouns.wwmx.cos.meta
/path/to/output/BrownNouns.wwmx.cos.npy
>>> filename = "/another/path/BrownNouns-else.wwmx.cos"
>>> cosMTX.save(filename=filename)
Saving matrix to file:
/another/path/BrownNouns-else.wwmx.cos.meta
/another/path/BrownNouns-else.wwmx.cos.npy
```
`load(filename, encoding='utf-8', fmt='NAN')`  
This method loads matrix from two matrix files (.meta and .npy). Except for the filename, please provide the encoding format of the meta file, and the _fmt_ of the matrix.  
```python
>>> from typetoken.Matrix import WWMatrix
>>> meta_fname = "/path/to/output/BrownNouns.wwmx.cos.meta"
>>> npy_fname = "/path/to/output/BrownNouns.wwmx.cos.npy"
>>> cosMTX = WWMatrix.load(meta_fname, npy_fname, fmt='cos')
```