## Introduction

The default capture template creates a new file per bibligraphic note, purely with `org-roam` compatibility in mind. 
The following examples show other sorts of workflow models and configurations.

## Capture to specific heading, prompting for file

The following capture template will capture to a heading whose name is the entry's title, creating it if it doesn't exist, in a filename read from the user:
```elisp
("@" "literature note" plain
 "%?"
 :target
 (file+olp
  "%(read-file-name \"Enter file to add note to:\")"
  ("${citar-title}"))
 :unnarrowed t :hook org-id-get-create)
```
`:hook` is documented in `org-capture-templates`. We use it to turn the heading into a node if it isn't already one, so that `citar-org-roam--create-capture-note` adds the ref to it. Without this, the ref will be added to a higher-level node if there is one.


## Multiple notes/references per file

TODO

## Org-Noter integration

TODO