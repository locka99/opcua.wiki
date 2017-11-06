Basic config info

1. Client and server have configuration options
2. Configuration may be done in code via Server / ServerConfig or Client / ClientConfig, or loaded from a config file
3. Config files are defined in YAML, i.e. it's a relatively terse descriptive format of the endpoints and other info you need for either a server
4. OPC UA uses serde for serialization so if YAML is a problem for some reason, other formats could be supported, but so far it's working out nicely.
5. Look at the samples/client.conf and samples/server.conf for example files. These are automatically created by unit tests so they are always up to date.
6. Look at the test cases that generate these files to learn how to do the same thing programmatically

## Server

Server config:

1. Application name and uri
2. Product uri
3. Pki directory for certificates etc.
4. Flag to auto create certs if none are found. Use this for testing only.
5. TCP config info - hello timeout, host, port
6. User identity tokens - usernames and passwords. A special "anonymous" token exists for anonymous connections
7. Endpoints. Each specifies a path, a security policy, a security mode and a list of user identity tokens it allows, including anonymous

## Client

Client config:

1. Application name and uri
2. Flag to auto create certs
3. Flag to auto trust servers
4. Pki directory for certificates etc.
5. User tokens the client can use, each defined by an id. A special "anonymous" token is implicit.
6. Default endpoint. The id of the endpoint to use in the absence of the user specifying another one.
7. Endpoints. These are endpoints the client can connect to, each identified by an id and specifying a url, security policy, security mode and the user token id to connect with.
