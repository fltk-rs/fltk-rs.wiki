We basically have multiple ways to handle events in FLTK:
- We can use the set_callback() method, which is automatically triggered with a click to our button.
- We can use the handle() method for fine-grained event handling.
- We can use the emit() method which takes a sender and a message, this allows us to handle events in the event loop.

### Setting the callback
Part of the WidgetExt trait is the set_callback method:
```rust
use fltk::*;

fn main() {
    let app = app::App::default();
    let mut my_window = window::Window::new(100, 100, 400, 300, "My Window");
    let mut but = button::Button::new(160, 200, 80, 40, "Click me!");
    my_window.end();
    my_window.show();
    but.set_callback(|| println!("The button was clicked!"));
    app.run().unwrap();
}
```
The set_callback method has a second variant, unimaginatively called set_callback2, where the closure takes a mutable reference to the widget itself.
```rust
use fltk::*;

fn main() {
    let app = app::App::default();
    let mut my_window = window::Window::new(100, 100, 400, 300, "My Window");
    let mut but = button::Button::new(160, 200, 80, 40, "Click me!");
    my_window.end();
    my_window.show();
    but.set_callback2(|b| b.set_label("Clicked!"));
    app.run().unwrap();
}
```
The set_callback() methods have default triggers varying by the type of the widget. For buttons it's clicking or pressing enter when the button has focus.
This can be changed using the set_trigger() method. For buttons this might not make much sense, however for input widgets, the trigger can be set to "CallbackTrigger::Changed" and this will cause changes in the input widget to trigger the callback.
```rust
let mut inp = input::Input::new(/* params */);
inp.set_trigger(CallbackTrigger::Changed);
inp.set_callback2(|i| println!("my current value is: {}", i.value());
```

### Using the handle method
The handle method takes a closure whose parameter is an Event, and returns a bool for handled events. The bool lets FLTK know whether the event was handled or not.
The call looks like this:
```rust
use fltk::*;

fn main() {
    let app = app::App::default();
    let mut my_window = window::Window::new(100, 100, 400, 300, "My Window");
    let mut but = button::Button::new(160, 200, 80, 40, "Click me!");
    my_window.end();
    my_window.show();

    but.handle(|event| {
        println!("The event: {:?}", event);
        false
    });
    
    app.run().unwrap();
}
```
This prints the event, and doesn't handle it since we return false. Obviously we would like to do something useful, so change the handle call to:
```rust
    but.handle(|event| match event {
        Event::Push => {
            println!("I was pushed!");
            true
        },
        _ => false,
    });
```
Here we handle the Push event by doing something useful then  returning true, all other events are ignored and we return false.

Like the set_callback method, this also has a second flavor handle2() where the closure also has a parameter which is the widget itself:
```rust
    but.handle2(|b, event| match event {
        Event::Push => {
            b.set_label("Pushed");
            true
        },
        _ => false,
    });
```

### Using messages
This allows us to create channels and a Sender and Receiver structs, we can then emit messages (which have to be Send + Sync safe) to be handled in our event loop. The advantage is that we avoid having to wrap our types in smart pointers when we need to pass them into closures or into spawned threads.
```rust
use fltk::*;

fn main() {
    let app = app::App::default();
    
    let mut my_window = window::Window::new(100, 100, 400, 300, "My Window");
    let mut but = button::Button::new(160, 200, 80, 40, "Click me!");
    my_window.end();
    my_window.show();

    let (s, r) = app::channel();
    
    but.emit(s, true);

    while app.wait() {
        if let Some(msg) = r.recv() {
            match msg {
                true => println!("Clicked"),
                false => (), // Here we basically do nothing
            }
        }
    }
}
```