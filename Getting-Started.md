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
By Constructing the MCP Mediator, we are decating all the information about the protocol an server funtionality of the MCP Mediator Server. most of the configurations defined at this point of the time and can not be changed later!
```java
DefaultMcpMediator mediator = new DefaultMcpMediator(config);
```
-  Stores your McpMediatorConfigurationSpec (transport, serverName, version, etc.).
-  Initializes internal lists for handlers and listeners.

Read more about the available configuration point  on the [Configuration](/wiki/Configuration) page.

2. **Handler Registration**
3. **Initialization**
4. **Incoming Request**
5. **Dispatching**
6. **Tool Execution**
7. **Response Delivery**
8. **Lifecycle Hooks**

