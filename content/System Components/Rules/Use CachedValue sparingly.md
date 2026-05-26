---
type: 
created: 2024-03-06 17:05
tags:
  - AutoCAD/LISP/Rules
---
# Use CachedValue sparingly

CachedValue allows for complex values or even external data to be read into memory once and stored in a backing variable for faster retrieval later.


```LISP
(defun LotsOfEquipmentInformation ()
	(CachedValue '#LotsOfEquipmentInformation# 'InformationGettingFunction)
	)
```
Having defined this function, ```(LotsOfEquipmentInformation)``` can be called anywhere we need the info. CachedValue will first check the backing variable for value and return it if there is any. If that variable is nil, it will instead run the function provided, and store the result of that in the backing variable.

This depends upon the backing variable, and great care is required to ensure we don't accidentally overwrite it anywhere along the way
It uses a backing variable that is global unless great care is taken to scope the variable in a function and call CachedValue from there. 


