echo $USER      '$USER'      '   $USER   '   "'$USER'"   "$USER"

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
_this evaluates not_

ls "-l -a"
_this evaluates not_

echo "cat lol.c | cat > lol.c"

## single Quotes
ls 'src'
_this should work___

ls ''
_this evaluates not_

echo '$USER > huhu'
_this evaluates not_

echo '$USER > huhu | nothing | wc'
_this evaluates not_

echo '$USER'
_this evaluates not_

## env
env

## export
unset TERM
clear
TERM=xterm-256color
export TERM
clear

## unset
see above

## cd
cd src/vars
cd ..
cd ../..
pwd
cd minishell
cd .

## pwd
pwd
cd ..
pwd
cd minishell
pwd

