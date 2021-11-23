Handle your registered project repogitory

# list
Show project slug list thats team locked.
If you want it show more than 5 projects, add option `-L`.
### Usage
```sh
goft repo list [-L <limit>]
```

# clone
Clone project current repogitory.
If second argument is none, the name of a new directory to clone into is project slug (first argument).
### Usage
```sh
goft repo clone <project slug> [<directory>]
```