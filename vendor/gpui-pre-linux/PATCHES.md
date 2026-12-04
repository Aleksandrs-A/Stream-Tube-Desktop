# Patches to `gpui-pre-linux`

Copy of [gpui-pre-linux 0.3.12](https://crates.io/crates/gpui-pre-linux)
(Zed's `gpui_linux` crate, Apache-2.0) with one fix in
`src/linux/wayland/client.rs`: touchscreens work on Wayland.

The Wayland client bound only `wl_keyboard` and `wl_pointer`, so a touchscreen
did nothing (issue #343). It now binds `wl_touch` when the seat has the Touch
capability and forwards each contact as a raw `PlatformInput::Touch`
(`TouchEvent`). GPUI core's portable `TouchGestureRecognizer` then turns taps
into clicks and one-finger pans into `ScrollSource::Touch` scrolls with
momentum, the same path the Windows backend relies on, instead of a drag that
selects text.

- Compositor touch ids can be reused, so each contact gets a fresh `TouchId`.
- Each contact stays with the window it started on.
- `wl_touch::Event::Cancel` sends `TouchPhase::Cancelled` for every active contact.
