## Why an MCP Mediator?

At its core, the MCP Mediator is about **extensibility** and **composition**:

- **Aggregate existing MCP servers**  
  Many services already expose MCP‑compatible endpoints (e.g. language models, Docker, Dropbox). A Default Mediator lets you bring all of those under one roof without touching each server’s code.  

- **Inject new functionality**  
  By simply writing and registering a new `McpMediatorRequestHandler`, you “plug in” a brand‑new tool or workflow (for example, a Kubernetes handler, a database query tool, or custom domain logic).  

- **Unified transport/shipping**  
  You get STDIO, SSE or even HTTP/S transports “for free” via configuration. No need to rewire JSON‑RPC, message framing, retries, etc., every time.  

Put another way, the Default Mediator is your **extension bus**: it wires up all existing tools and gives you a clean hook to add whatever you need next.

---

## DefaultMcpMediator Lifecycle & Call Trace

Below is a step‑by‑step view of what happens from startup through handling a single request:

1. **Construction**
By constructing the MCP Mediator, we are defining all the protocol-related and server functionality details of the MCP Mediator Server. Most of the configurations are set at this point in time and cannot be changed later.

```java
DefaultMcpMediator mediator = new DefaultMcpMediator(config);
```
-  Stores your McpMediatorConfigurationSpec (transport, serverName, version, etc.).
-  Initializes internal lists for handlers and listeners.

Read more about the available configuration point  on the [Configuration](Configuration) page.

2. **Handler Registration**

```java
mediator.registerHandler(new DockerMcpRequestHandler());
mediator.registerHandler(new MyCustomHandler());
```
`McpRequestHandler` is the main component for expanding the functionality, connecting to existing servers, connection to existing server layers, and invoing any form of procss. There are some implementations avilable as exmaples. During the request handler registration, MCP Mediator:
-  Internally adds each handler to a List<McpMediatorRequestHandler>.
-  Creates a map between all the recievable/handlable request and their approporate requst handler.

> [!IMPORTANT]  
> No network I/O happens yet—just in‑memory registration.

we can register request handler after initializing/starting tht Mediator instance, it will update the recievable/handlable request map, registers the new handler as a MCP Tool and notify the clients of the change in the list of available tools.

3. **Initialization**
4. **Incoming Request**
5. **Dispatching**
6. **Tool Execution**
7. **Response Delivery**
8. **Lifecycle Hooks**

