The most powerful feature of autocompose is the ability to dynamically build docker-compose files with ease.
This is done with the `autocompose compose` command.

### Usage
```
autocompose up <scenario|service>...
```

The `autocompose compose` command takes one or more scenarios and/or services from your autocompose path, applies any `autocompose templates`, and prints out the resulting docker-compose file.

### Steps

1. Get all services from the given scenarios
2. Add `autocompose-template`s to services
3. Get the docker-compose.yml file for the scenario, if it exists.
4. Apply any template variables
5. Print a docker-compose file to stdout

#### 1. Get all services from the given scenarios

### Example

