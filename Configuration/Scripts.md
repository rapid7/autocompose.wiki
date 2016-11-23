Autocompose scripts are bash scripts stored in you `AUTOCOMPOSE_PATH` with a sub-path of `scripts`

For example, if a script is called `cool-script`, it needs its own directory `./scripts/cool-app` in an autocompose config directory.
Each script must be called `script.sh`.

### Scenarios

Scripts are used in scenarios. See [`scenarios`](https://github.com/rapid7/docker-autocompose/wiki/Scenarios) for how to add scripts to scenarios.

### Example

An example script might be:
```
#!/sur/bin/env bash
echo "What now brown cow?"

```
