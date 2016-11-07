The most powerful feature of autocompose is the ability to dynamically build docker-compose files with ease.
This is done with the `autocompose compose` command.

The `autocompose compose` command takes one or more scenarios and/or services from your autocompose path, applies any `autocompose templates`, and prints out the resulting docker-compose file.

### Steps

1. Get all services from the given scenarios
2. Lookup the `autocompose-template` list for each service.
3. Apply templates to services
4. Print a docker-compose file to stdout

#### 1. Get all services from the given scenarios

### Example

