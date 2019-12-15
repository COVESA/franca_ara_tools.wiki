# Set up the command line environment in GNU/Linux

After having installed FARACON, the directory TODO may be copied in any place of the filesystem where it seems more appropriate to be. Let's suppose we use $HOME/FARACON.

cp ....

In order to ease the usage of FARACON, the $PATH environment variable can be set in order to launch the tool without having to specify the absolute path of the executable:

export PATH=$PATH:$HOME/FARACON/bin

In order this change to be permanent, the previous line can be added to $HOME/.bashrc if you are using bash, $HOME/.shrc if you are using sh. For other shells, please check the shell's documentation.

# Command Line options

faracon --help will print the following output

output

Examples:

TODO
