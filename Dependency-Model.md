## Example Sentences
```
The boy eats a tasty apple
The boys live in a small village
The boy closes the red door
The red door closes
The green door opens
The girl opens the green door
The boy gives a green apple to the girl
The friendly girl gives a red apple to the hungry boy
The girls give the boy an apple
```
Transformed into `conll` format:
```
<s>
The	DT	the	1	2	det
boy	NN	boy	2	3	nsubj
eats	VBZ	eat	3	0	ROOT
a	DT	a	4	6	det
tasty	JJ	tasty	5	6	amod
apple	NN	apple	6	3	dobj
</s>
...
```

## Process procedure
### Set corpus format
After integration into the **typetoken** model, we can use the same way to set corpus format,
```
settings["line-machine"] = "([^\t]+)\t([^\t]+)\t([^\t]+)\t([^\t]+)\t([^\t]+)\t([^\t]+)"
settings['line-format'] = 'word,pos,lemma,curId,toId,rel'
settings['type'] = 'lemma'
settings['colloc'] = 'lemma'
settings['token'] = 'lemma/fid/lid'
formatter = CorpusFormatter(settings)
```
and test for an example line.
```
line = 'boy	NN	boy	2	3	nsubj'
match = formatter.match_line(line)
type_ = formatter.get_type(match)
token = formatter.get_token(match, 'fname', '1')
print(type_, ',', token)
# boy , boy/fname/1
```

### Read templates
Read templates in file and the templates are stored as `PathTemplate` object.
```
dephan = DepRelHandler(settings)
path_fname = "/path/to/template.txt"
dephan.read_template(path_fname)
```
The templates in file look like:
```
(\w+/NN)\w*:(nsubj):(\w+/V)\w*
(\w+/NN)\w*:(dobj):(\w+/V)\w*
(\w+/NN)\w*:(amod):(\w+/JJ)\w*
(\w+/NN)\w*:(pobj):(\w+/IN)\w*:(prep):(\w+/V)\w*
(\w+/NN)\w*:(nsubj):(\w+/V)\w*:(dobj):(\w+/N.)\w*
(\w+/NN)\w*:(dobj):\w+/(V)\w*:(nsubj):(\w+/N.)\w*
```

### Match sentences
The usage of method `build_dep_rel()` is the same as `make_item_freq()` and `make_col_freq()`.  
You can either use the selected files by specifying `fnames` file or process all files in `corpus path`.
```
dep_fnames = "/path/to/toy.fnames"
rels = dephan.build_dep_rel(fnames=dep_fnames)
```

## Result
The result matches/relations are stored, for each template, in a list of tuples of `words/types`.  
For example, `(\w+/NN)\w*:(nsubj):(\w+/V)\w*` has 9 matches (each sentence has a match):
```
'boy/NN', 'eat/VBZ'
'boy/NNS', 'live/VBP'
'boy/NN', 'close/VBZ'
'door/NN', 'close/VBZ'
'door/NN', 'open/VBZ'
'girl/NN', 'open/VBZ'
'boy/NN', 'give/VBZ'
'girl/NN', 'give/VBZ'
'girl/NNS', 'give/VB'
```