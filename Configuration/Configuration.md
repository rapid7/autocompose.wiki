Autocompose requires you to set one or many directories as `autocompose path directories`.

Set the environment variable `AUTOCOMPOSE_PATH` in your `~/.bashrc`.
Just like `PATH`, directories are separated by colons.
Some examples are:
 - `export AUTOCOMPOSE_PATH=/my/autocompose/config/directory`
 - `export AUTOCOMPOSE_PATH=/path/one:/path/two`

In each autocompose path directory, the following sub folders must exist:
 - `services`
 - `scenarios`
 - `images`
 - `templates`
 - `environments`
 - `scripts`

