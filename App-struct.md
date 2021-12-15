The crate offers an App struct in the app module. Initializing the App struct initializes all the internal styles, fonts and supported image types. It also initializes the multithreaded environment in which the app will run.
```rust
use fltk::*;

fn main() {
    let app = app::App::default();
    app.run().unwrap();
}
```
The run methods runs the event loop of the gui application.
To have fine grained control of events, you can use the wait() method.
```rust
use fltk::*;

fn main() {
    let app = app::App::default();
    while app.wait() {
        // handle events
    }
}
```

Furthermore, the App struct allows you to set the global scheme of your application using the with_scheme() initializer:
```rust
use fltk::*;

fn main() {
    let app = app::App::default().with_scheme(app::Scheme::Gtk);
    app.run().unwrap();
}
```
This will give your application a Gtk app appearance. There are other schemes: Basic, Gtk, Plastic and Gleam.