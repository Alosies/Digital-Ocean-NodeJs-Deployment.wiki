# FINDING SSH KEY

### Check for SSH Key
`ls -la ~/.ssh`


### This copies the key so you can paste with command + V
`pbcopy < ~/.ssh/id_rsa.pub`

### This prints it in the command line for manual copying
`cat ~/.ssh/id_rsa.pub`