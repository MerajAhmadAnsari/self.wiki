# Generic things
## create file with current date and time
```
touch $( date '+%Y-%m-%d_%H-%M-%S' )
```

# Shell Scripting

## Command Line Argument
```
$0 - script name
$1-$9 - command line parameters
$# - total number r of argument
$* - all argument
$$ - PID of scripts
$! - most recent background task PID
```

## For loop
```
for  <variable> in {<range start>...<range end>}
do
  # Do something
done
```

## Resource
1. https://devhints.io/bash - Shell scripting cheat sheet