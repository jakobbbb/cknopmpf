# cknopmpf

/knɔmpf/ is a beamer theme.

## install

Symlink the `.sty` to `~/texmf/tex/latex/cknopmpf/cknopmpf.sty`, or
simply run `make install`.

## options

`german`:  Use German language instead of English.  Loads `ngerman`
babel and uses German labels for custom environments.

`light`:  Switches the theme from dark to light.

`fancytitles `:  Uses fancy italics titles.

`shorttitle`:  Puts the title of the talk in the footer, next to the
names, instead of the section name.

`theoremnumbers`:  Number theorems, definition etc.

## features

*Blackboard Slides* are slides that only have a title but their content
is blank.  They are indented to be drawn on during a lecture.
Create blackboard slides with the `\blackboardframe{Example Title}`
command.  You can also add the same blackboard frame mutliple times:
`\blackboardframe[42]{Example Title}`.

If beamer is used with the handout option:
```tex
\documentclass[handout]{beamer}
```
Blackboard slides will not be shown.


## examples

there's also some real-world examples on my [home page](http://jakob.ruckel.de/project/cknopmpf/)

![example-0](example-imgs/example-0.png)
![example-1](example-imgs/example-1.png)
![example-2](example-imgs/example-2.png)
![example-3](example-imgs/example-3.png)

Light theme with fancy titles:

![example-4](example-imgs/example-4-light.png)
