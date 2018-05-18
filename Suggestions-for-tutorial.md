1. In section 1.4., the variable freqDict is actually itemDict from previous snippets. It should be the same name or there should be a clarification.

2. I would add some warning on how the itemDict (or freqDict) will be used in the workflow, so it's easier to plan how they are going to be cut and why. My suggestions is something on the lines of:
The length of these files will determine the size of the matrices to be generated along the workflow. Their content will define the information available in them.
For the collocation matrix, you will need two files (which could of course be the same): one for _target words_ (rows of the collocation matrix) and one for _context words_ (columns of the collocation matrix). If the length of the _target words_ file is A and the length of _context words_ is B, the size of the collocation matrix will be AxB.
That said:
* When you generate a cosine similarity matrix, it will compare the rows, that is, the _target words_. The size of the cosine similarity matrix will then be AxA.
* When you get the token level matrix, you will use the _target words_ as context features in the first step, but the features of the final matrix will be the _context words_. If you have C tokens, then, you will first generate a matrix of CxA and then end up with a matrix of CxB (B-dimensional token vectors). The cosine similarity matrix at vector level will be CxC.
If your matrices are too large, the computing time might be too long, but the longer your vectors are, the more features you can compare. You might want to take this to account while filtering the frequency wordlists.


3. In section 1.5., after importing ColFreqManager, we need `from typetoken.Dict import CollocDict`.

4. We should add specific instructions for reloading files that we can save. From the corresponding issue:
There are classes for different formats of matrices. WCMatrix is for collocate frequency matrix and pmi matrix. WWMatrix is for row-wise cos similarity matrix and similarity rank matrix. CCMatrix is for column-wise cos similarity matrix and similarity rank matrix. And for the token level there are also TCMatrix, TVMatrix.
To load these matrices, use following codes.
```
>>> filename = "/path/to/output/xxx.wcmx.freq.json"
>>> freqMTX = WCMatrix.load(filename, fmt='freq')
>>> filename = "/path/to/output/xxx.wcmx.pmi.json"
>>> pmiMTX = WCMatrix.load(filename, fmt='pmi')
>>> meta_fname = "/path/to/output/xxx.wwmx.cos.meta"
>>> npy_fname = "/path/to/output/xxx.wwmx.cos.npy"
>>> cosMTX = WWMatrix.load(meta_fname, npy_fname, fmt='cos')
```
Please remember to specify the fmt when loading matrices. This fmt (actually format in Matrix class) attribute is necessary when you save matrices by default name. (ALTHOUGH when I tried it with TCMatrix, it rejected the fmt argument)
Before using WCMatrix, WWMatrix, CCMatrix to load matrices, remember to import them:
```
>>> from typetoken.Matrix import WCMatrix
```

5. In section 2.1. we reuse good old itemDict (renamed freqDict in section 1.4). It would be useful to remind the user to load it, because it's likely to have been done much earlier. It's used to get the frequency of the types for the token vectors, so it doesn't need to be the original itemDict, as long as it includes that type.

6. The file saved with `tcMTX.save()` is not the tvman used in later stages. It would be useful to either save that same tvman or know how to recover it from tcMTX.

7. In section 2.3., the explanation of the weighting operation is misleading. We are not multiplying the token-by-context boolean matrix with a transposed type weight matrix, and if we were we would be expecting the columns of the former to match the rows of the latter, and that's not the case. Here's what I suggest for explanation (to be refined in something more clear if necessary). This derives from my understanding of the make_tc_weight_matrix method in Manager.py, I hope it's correct.
The method `make_tc_weight_matrix()` of tvman (product of TokVecManager and then the application of the `make_token_context_position()` method) takes a transposed type-weight matrix as argument (twMTX). The columns of twMTX are the context features of tvman, and the types of the tokens we selected must be among the rows of twMTX. The number of rows of twMTX does not matter, because those that don't match the types of the tokens are simply ignored.
For each token in tvman, this method selects the type from the rows of twMTX and multiplies the value of each cell of the token's row by the corresponding value in the type's row of twMTX. The result is a matrix with the same size as tvman but weighted values (tcWeightMTX).
(Later, in the transition between tcWeightMTX and tokvecs)
The rows of the second order co-occurrence matrix (soccMTX) should be the columns of tvman. Thus, the `make_token_vector()` method of tvman, which takes soccMTX and tcWeightMTX as arguments, multiplies these two matrices, and the result is a matrix with as many rows as tvman (the tokens) and as many columns as soccMTX (the context words of the pmi matrix).
