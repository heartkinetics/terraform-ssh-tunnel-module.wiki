# Python Path

A problem met using the module is that it doesn't seem to find Python, even if it is installed. To check if the module can find python the command 
`which python` should return the path to the executable. If the return is empty, check if the same command with python2 ou python3 depending of the version you use. Then, creating a link shoud resolve the problem. example:
`sudo ln -s /usr/local/bin/python3.9 /usr/bin/python`



# SSH User

By default, the ssh user given to the module is empty. Therefore, it will use the user of the environnement where terraform is launched. Make sure that it is the same as your environnement user, if not make sur to give your user as a variable.