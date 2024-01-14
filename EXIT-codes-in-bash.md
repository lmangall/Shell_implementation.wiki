in Bash:
ls | wc | asdf
-> echo $? is 127

asdf | ls | wc
-> echo $? is 0

ls | asdf | wc
-> echo $? is 0
