The `autocompose init` command performs some useful initialization which makes autocompose easier to use.

### Usage:
```
source autocompose init
```

It is highly recommended that you initialize autocompose in your `~/.bashrc` file.
```
echo 'source autocompose init' >> ~/.bashrc
```

Note that the `autocompose init` command should be sourced and not executed directly.
This is so it can adjust environment variables in your current shell.
Running autocompose directly will not set up BASH autocompletion.

### Example

Here is what it looks like when you run `autocompose init` directly:
```
user@computer:~$ autocompose init
The init command needs to be sourced, as it adjusts environment variables in your current shell.
Run 'source autocompose init' to get its full benefits.
user@computer:~$ 
```

When sourced, the `autocompose init` command has no output:
```
user@computer:~$ source autocompose init
user@computer:~$ 
```

### Bash completion
The `autocompose init` command sets up Bash autocompletion. Not only are
the different autocompose commands auto-completed, but also autocompose
services and scenarios are also auto-completed.
