# Connector Trait

The Connector trait is Rigging's abstraction for pluggable networking. It allows different applications to use different transports (Unix sockets, TCP, Tor).

## The Trait

```rust
/// Trait for custom network connectors
pub trait Connector: Send + Sync {
    /// Check if this connector allows the given URL
    fn allows_url(&self, url: &TransportUrl) -> bool;

    /// Connect to the given URL, returning a stream
    fn connect(&self, url: &TransportUrl) -> Result<Box<dyn AsyncReadWrite>, ConnectError>;
}
```

## Built-in Connectors

### UdsConnector (for Harbor)

Unix Domain Sockets only. Blocks all TCP/network access.

```rust
pub struct UdsConnector;

impl Connector for UdsConnector {
    fn allows_url(&self, url: &TransportUrl) -> bool {
        // Only allow Unix sockets and Windows named pipes
        matches!(url.transport, Transport::Unix | Transport::Pipe)
    }

    fn connect(&self, url: &TransportUrl) -> Result<Box<dyn AsyncReadWrite>, ConnectError> {
        match &url.transport {
            Transport::Unix(path) => Ok(Box::new(UnixStream::connect(path)?)),
            Transport::Pipe(name) => Ok(Box::new(NamedPipeClient::connect(name)?)),
            _ => Err(ConnectError::Blocked),
        }
    }
}
```

### TcpConnector (for Compass)

Standard TCP networking for normal web browsing.

```rust
pub struct TcpConnector;

impl Connector for TcpConnector {
    fn allows_url(&self, url: &TransportUrl) -> bool {
        true // Allow all URLs
    }

    fn connect(&self, url: &TransportUrl) -> Result<Box<dyn AsyncReadWrite>, ConnectError> {
        let addr = url.socket_addr()?;
        Ok(Box::new(TcpStream::connect(addr)?))
    }
}
```

### TorConnector (for Compass)

Routes traffic through Tor via the Corsair daemon.

```rust
pub struct TorConnector {
    corsair: CorsairClient,
}

impl Connector for TorConnector {
    fn allows_url(&self, url: &TransportUrl) -> bool {
        true
    }

    fn connect(&self, url: &TransportUrl) -> Result<Box<dyn AsyncReadWrite>, ConnectError> {
        // Connect via Corsair IPC
        self.corsair.connect(url)
    }
}
```

## Using Connectors

When creating a WebView, you pass the connector:

```rust
// Harbor: UDS only
let webview = WebView::new(config, UdsConnector, &window)?;

// Compass: TCP for normal browsing
let webview = WebView::new(config, TcpConnector, &window)?;

// Compass: Tor for privacy mode
let webview = WebView::new(config, TorConnector::new(corsair), &window)?;
```

## Why Pluggable Connectors?

1. **Security**: Harbor blocks network access entirely
2. **Privacy**: Compass can route through Tor
3. **Flexibility**: Applications choose their networking model
4. **Testing**: Easy to mock for testing

## See Also

- [[WebView-API]]
- [[Transport-URLs]]
- [[Architecture]]
