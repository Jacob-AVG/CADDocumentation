---
tags: #AutoCAD/LISP/Rules 
created: 2024-03-07 20:04
---
# Avoid setting variables in the global namespace


## Why?
- Variables take up space in memory. 
- Variables that are global are volatile. Anything could change them, or they could affect other functions.


## What to do instead
- Scope as many variables as you can.
- Avoid using variables where possible. Create functions that receive a value as an argument, that way it can be reused through the function without incurring memory overhead.
- Pass [[AssocObj|objects]] around instead. Objects are wrapped up in a single variable, that way there's less individual things hanging around