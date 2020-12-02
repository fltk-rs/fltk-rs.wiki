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
```
let mut inp = input::Input::new(/* params */);
inp.set_trigger(CallbackTrigger::Changed);
inp.set_callback2(|i| println!("my current value is: {}", i.value());
```