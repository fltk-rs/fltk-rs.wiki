We basically have multiple ways to handle events in FLTK:
- We can use the set_callback() method, which is automatically triggered with a click to our button.
- We can use the handle() method for fine-grained event handling.
- We can use the emit() method which takes a sender and a message, this allows us to handle events in the event loop.
- We can define our own event, which can be handled within another widget's handle method (unsafe).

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

### Creating our own events
FLTK recognizes 29 events which are listed in enums::Event. However it allows us to create our own events using the app::handle(i32, window) call. The handle function takes an arbitrary i32 value as a signal, which can be handled within another widget's handle() method, the other widget needs to be within the window that was passed to app::handle.
In the following example, we create a window with a frame and a button. The button's callback sends a CHANGE_FRAME Event through the app::handle function. The CHANGE_FRAME signal is queried in the frame's handle method.
```rust
use fltk::*;

const CHANGE_FRAME:i32 = 100;

fn main() {
    let app = app::App::default();
    let mut win = window::Window::default().with_size(600, 400);

    let mut frame = frame::Frame::default()
        .with_size(400, 300)
        .center_of(&win)
        .with_align(Align::Top | Align::Inside);

    frame.set_frame(FrameType::EngravedBox);

    let mut but = button::Button::default()
        .with_size(80, 40)
        .with_label("Click")
        .center_of(&frame);

    win.end();
    win.show();

    but.set_callback(move || unsafe { let ret = app::handle(CHANGE_FRAME, &win); println!("{}", ret); });

    frame.handle2(move |f, ev| {
        if ev as i32 == CHANGE_FRAME {
            f.set_label("Works");
            true
        } else {
            false
        }
    });

    app.run().unwrap();
}
``` 
The sent i32 signal can be created on the fly, or added to a const local or global, or within a `#[repr(i32)]` enum. 

#### Advantages:
- No overhead.
- The signal is dealt with like any fltk event.
- the app::handle function returns a bool which indicates whether the event was handled or not.

#### Disadvantages:
- The signal can only be handled in a widget's handle method.
- The signal is inaccessible within the event loop (for that, you might want to use WidgetExt::emit or channels described previously in this page). 
- The value sent should also not conflict with an existing enums::Event value
- The value should not be fmt::Debug printed (`println!("{:?}", ev)`).
