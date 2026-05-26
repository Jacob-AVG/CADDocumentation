---
type: LISPSystemConcept
tags:
---

In classic super-efficiency brainspace, I decided that sometimes it's a pain to do the following:
```
(setq ListOfNumbers (list 1 2 3))
...
...
(setq ListOfNumbers (append ListOfNumbers (list 4)))
```

This starts to really get to be a pain when it's happening a lot.


Instead, I have created some code that will work different:
```
(setq ListOfNumbers (list 1 2 3))
...
...
(AppendToListVar 'ListOfNumbers (list 4 5))
...
(AppendToListVar 'ListOfNumbers 6)
```

Either of these will append the new value to the list variable and store it back.  It's slightly less code and is easier to read.