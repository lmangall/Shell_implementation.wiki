## Simple Command
ls
/bin/ls
date
whoami

## Arguments
/bin/ls src
/bin/ls src/vars
touch filetest
cp Makefile filetest
cat filetest
mkdir foldertest
ls -l -a

## exit
exit
exit 42
exit -666
exit 123 456

## return value of a process
/bin/ls
asdf
expr $? + $?

## signals
use the evaluation sheet

## Double Quotes
ls "src" 
_this should work___

ls "    src   "
_this not_

ls "-l -a"
_this not_


