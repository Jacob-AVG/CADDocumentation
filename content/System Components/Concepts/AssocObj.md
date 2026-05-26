---
type: LISPSystemConcept
tags:
---

---
# AssocObj
---



A list of assoc pairs.
In other languages, considered a list of key-value pairs.

(("PROPERTYA" . 12)
 ("PROPERTYB" . "Words")
 )

These keys are case-sensitive, so I need to ensure I use the same key to access this data anywhere.

I have written some functions for handling these types of objects in a consistent manner.  
```LISP
(AssocObj:GetValue Obj Key)

(AssocObj:SetValue Obj Key Value)
```

These are not meant to ever be used directly, instead I am meant to use the 
[[MakeAssocObject Command]]

[[MakeAssocObject Command|MakeAssocObject]] launches a dialog where I can provide a class name and some property or method naming, and generate a clump of code for handling an assocObj:

```LISP
(defun SampleObject:Set:Name (This Value) (AssocObj:SetValue This "Name" value))
(defun SampleObject:Get:Name (This) (AssocObj:GetValue This "Name" ))

(defun SampleObject:Set:Description (This Value) (AssocObj:SetValue This "Description" value))
(defun SampleObject:Get:Description (This) (AssocObj:GetValue This "Description"))
```


Most of the time, the string keys in these functions will be replaced with a new function:

```LISP
(defun Key:Name () "Name")
```

And then any instances of "Name" will be replaced with calls to that function.

Ideally, the key is only used in the ```CustomObject:Set:Prop``` and ```CustomObject:Get:Prop``` functions, so the key doesn't technically need to be made into a function.



This assocObj can also be created as a new object if we write a function for it:
```LISP
(defun SampleObject:New ( / Obj)
	(setq Obj (SampleObject:Set:Name Obj "Default Name")
	      Obj (SampleObject:Set:Description Obj "")
	      )
	Obj
)
```

This function could have arguments to create the object with starting values, or it could be created empty.  By default as well, a nil variable can be set as if it's one of these assocObj objects.

Setting the value of an object is done through a standard setq call:

```LISP
(setq ThisObj (GetCurrentSelectedObjectFromADialogOrSomething))
(setq ThisObj (SampleObject:Set:Name ThisObj "New Name"))
```

In the above example, we retrieved an object from memory in some way, like if the user has it selected in a dialog.  Then the name is set to "New Name".

This object is technically a new object, and if there is a list of the objects, we would need to update that list, or replace the old one with the new one.


There WAS written a separate type of object, called a RegisteredReferenceObject, that involved storing simply a reference to the object in memory, and allowing it to be updated without using setq inline.  RegisteredReferenceObject is complicated to use, and has severe potential for memory leaks, and so should ideally be avoided, and standard AssocObjs should be used instead.
