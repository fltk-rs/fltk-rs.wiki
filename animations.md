Animations can be shown in fltk-rs using several mechanism:

1- Spawning a thread:
This ensures we don't block the main/ui thread:
```rust
use fltk::{prelude::*, *};

fn main() {
    let a = app::App::default();
    let mut win = window::Window::default().with_size(400, 300);
    // our button takes the whole left side of the window
    let mut sliding_btn = button::Button::new(0, 0, 100, 300, None);
    win.end();
    win.show();

    sliding_btn.set_callback(|btn| {
        if btn.w() > 0 && btn.w() < 100 {
            return; // we're still animating
        }
        std::thread::spawn({
            let mut btn = btn.clone();
            move || {
                while btn.w() != 0 {
                    btn.set_size(btn.w() - 2, btn.h());
                    app::sleep(0.016);
                    app::awake(); // to awaken the ui thread
                    btn.parent().unwrap().redraw();
                }
            }
        });
    });
    a.run().unwrap();
}
```
2- Leveraging app::wait() and app::check()
fltk offers app::wait() and app::check() which allow updating the ui during a blocking operation:
```rust
use fltk::{prelude::*, *};

fn main() {
    let a = app::App::default();
    let mut win = window::Window::default().with_size(400, 300);
    // our button takes the whole left side of the window
    let mut sliding_btn = button::Button::new(0, 0, 100, 300, None);
    win.end();
    win.show();

    sliding_btn.set_callback(|btn| {
        if btn.w() > 0 && btn.w() < 100 {
            return; // we're still animating
        }
        while btn.w() != 0 {
            btn.set_size(btn.w() - 2, btn.h());
            app::sleep(0.016);
            btn.parent().unwrap().redraw();
            app::wait(); // or app::check();
        }
    });
    a.run().unwrap();
}
```

3- Timeouts
fltk offers timeouts for recurring operations. We can add a timeout, repeat it and remove it:
```rust
extern crate once_cell;

use fltk::{prelude::*, *};
use once_cell::sync::OnceCell;
use std::sync::Mutex;

static SLIDING_BTN: OnceCell<Mutex<button::Button>> = OnceCell::new();

fn callback() {
    let mut btn = SLIDING_BTN.get().unwrap().lock().unwrap();
    let new_width = btn.w() - 2;
    let height = btn.h();
    if new_width == 0 {
        app::remove_timeout(callback);
    } else {
        btn.set_size(new_width, height);
        btn.parent().unwrap().redraw();
        app::repeat_timeout2(0.016, callback);
    }
}

fn main() {
    let a = app::App::default();
    let mut win = window::Window::default().with_size(400, 300);
    let mut btn = button::Button::new(0, 0, 100, 300, None);
    btn.set_callback(|_| {
        app::add_timeout2(0.016, callback);
    });
    SLIDING_BTN.set(Mutex::new(btn)).unwrap();
    win.end();
    win.show();

    a.run().unwrap();
}
```
Notice we're using an external crate once_cell. 
We basically add the timeout when the user clicks the button, and depending on the size of the button we either repeat it or remove it.
