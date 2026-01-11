The Local Server acts as a bridge between your application (communicating via HTTP REST API) and the coffee machine (communicating via encrypted TCP packets).

# Why use the Local Server?

- **Speed:** Faster response times than cloud.
- **Privacy:** Data stays on your network.
- **Reliability:** Works even if the internet is down.

# Running the Server
You can start the server directly from the command line:

```
cremalink-server --ip 127.0.0.1 --port 10800
```
- --ip: The interface to bind to (default: 127.0.0.1).
- --port: The port to listen on (default: 10800).