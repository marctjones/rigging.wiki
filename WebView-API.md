# WebView API

Rigging's WebView API provides a clean interface for embedding Servo without exposing internal complexity.

## Core Types

### WebViewConfig

```rust
pub struct WebViewConfig {
    /// Initial URL to load
    pub initial_url: String,

    /// Window dimensions
    pub width: u32,
    pub height: u32,

    /// Device pixel ratio (for HiDPI)
    pub device_pixel_ratio: f32,
}
```

### WebView

```rust
pub struct WebView { /* internals hidden */ }

impl WebView {
    /// Create a new WebView with the given connector
    pub fn new<C: Connector>(
        config: WebViewConfig,
        connector: C,
        window: &Window,  // winit window
    ) -> Result<Self, WebViewError>;

    /// Navigate to a URL
    pub fn navigate(&mut self, url: &str) -> Result<(), WebViewError>;

    /// Process events - call from your event loop
    pub fn tick(&mut self) -> Vec<WebViewEvent>;

    /// Handle window resize
    pub fn resize(&mut self, width: u32, height: u32);

    /// Forward input events
    pub fn handle_input(&mut self, event: InputEvent);

    /// Render the current frame
    pub fn render(&mut self);

    /// Shutdown
    pub fn shutdown(self);
}
```

### WebViewEvent

```rust
pub enum WebViewEvent {
    /// Page title changed
    TitleChanged(String),

    /// URL changed (navigation or redirect)
    UrlChanged(String),

    /// Page started loading
    LoadStarted,

    /// Page finished loading
    LoadComplete,

    /// Navigation request (for intercepting external links)
    NavigationRequest { url: String, is_external: bool },

    /// Error occurred
    Error(String),
}
```

## Usage Example

```rust
use rigging::{WebView, WebViewConfig, UdsConnector};
use winit::event_loop::EventLoop;
use winit::window::Window;

fn main() {
    let event_loop = EventLoop::new();
    let window = Window::new(&event_loop).unwrap();

    let config = WebViewConfig {
        initial_url: "http::unix///tmp/app.sock/".to_string(),
        width: 800,
        height: 600,
        device_pixel_ratio: 1.0,
    };

    let mut webview = WebView::new(config, UdsConnector, &window).unwrap();

    event_loop.run(move |event, _target, control_flow| {
        // Handle events
        for event in webview.tick() {
            match event {
                WebViewEvent::TitleChanged(title) => {
                    window.set_title(&title);
                }
                WebViewEvent::NavigationRequest { url, is_external: true } => {
                    // Open external links in OS browser
                    open::that(&url).ok();
                }
                _ => {}
            }
        }

        // Render
        webview.render();
    });
}
```

## Event Loop Integration

Rigging handles the complexity of integrating with winit's event loop and Servo's internal event handling:

1. Call `webview.tick()` on each frame to process Servo events
2. Handle returned `WebViewEvent`s in your application
3. Call `webview.render()` to draw the frame
4. Forward input events via `webview.handle_input()`

## See Also

- [[Connector-Trait]]
- [[Architecture]]
