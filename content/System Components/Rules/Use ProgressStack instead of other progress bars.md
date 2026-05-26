---
tags: 
- AutoCAD/LISP/Rules
---
# Why?
- The standard acet-ui-progress has a limit on the number of steps, 32767. I ran into this issue when processing large quantities of things, so I would do some math and it got very complicated.  ProgressStack doesn't care what number you give it. it'll figure it out.
- Calls to setup acet-ui-progress will disable any existing progress bar action. ProgressStack can be stacked, and that stack is managed automatically
# Use

## Setup
Setup the progress stack with a message and the number of expected steps:
```LISP
(progress-stack-setup "Processing things..." numberOfItems)
```

Or just with a message:
```LISP
(progress-stack-justAMessage "Processing things...")
```

## Advance the Progress Bar
Advance the progress bar by one step:
```LISP
(progress-stack-advance)
```

## Terminate the Progress Bar
Close this instance of the ProgressStack:
```LISP
(progress-stack-reset)
```

## Hard Reset
It may be necessary, specifically in the [[Autolisp Error Trap]], to perform a hard reset of the progress stack:
```LISP
(progress-stack-hardReset)
```


# Finding Places it is required
Ideally, every progressbar is run through ProgressStack

acet-ui-progress is obvious, but especially where used with some math like 
```LISP
(>= someNumber (expt 2 15))
```


## Acet-ui-progress.lsp
Well shoot, but also possibly just fine...

Looks like I wrote a bunch of wrappers around acet-ui-progress that has nothing to do with the progress stack. I believe this is unnecessary.

I should be able to take all calls to these functions and use stack instead:

| Old                              | New                            |
| -------------------------------- | ------------------------------ |
| (acet-ui-progress-setup msg cnt) | (progress-stack-setup msg cnt) |
| (acet-ui-progress-advance)       | (progress-stack-advance)       |
| (acet-ui-progress-reset)         | (progress-stack-reset)         |

## Dos_progbar
wow, didn't think you were still here

| Old                     | New                               |
| ----------------------- | --------------------------------- |
| (dos_progbar msg count) | (progress-stack-setup msg count)  |
| (dos_progbar val)       | (progress-stack-advance) (mostly) |
| (dos_progbar)           | (progress-stack-reset)            |



---
# Todo
- [x] #task #autolispFixes  Replace wrapped acet-ui-progress-/* functions with progress-stack-/* functions ➕ 2024-02-28 ✅ 2024-02-28
- [x] #task #autolispFixes Replace dos_progbar with progress-stacks ➕ 2024-02-28 ✅ 2024-02-28
- [x] #task #autolispFixes replace base acet-ui-progress calls with calls to progress-stack funcitons ➕ 2024-02-28 ✅ 2024-02-28
- [x] #task Remove the acet-ui- wrapper functions and file ➕ 2024-02-28 ✅ 2024-02-28