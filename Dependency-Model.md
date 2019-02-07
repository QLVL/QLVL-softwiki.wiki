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

## Result
The result matches/relations are stored, for each template, in a list of tuples of `words/types`.  
For example, `(\w+/NN)\w*:(nsubj):(\w+/V)\w*` has matches:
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