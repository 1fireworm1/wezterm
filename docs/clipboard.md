# Clipboard

## Copy with the mouse

With the [default mouse bindings](config/mouse.md#default-mouse-assignments),
drag over text with the left mouse button and release it. WezTerm copies the
selected text to the system clipboard automatically. You don't need to press
a copy shortcut or enter [Copy Mode](copymode.md).

If an application in the pane is [tracking the mouse](config/mouse.md), hold
`SHIFT` while you drag and release to make a WezTerm selection instead.

## Paste the copied text

- **System clipboard:** Use the usual paste command in another application.
  In WezTerm, the [default paste shortcuts](config/default-keys.md) include
  `CTRL-SHIFT-V` and, on macOS, `CMD-V`.
- **Primary selection:** On X11 and Wayland compositors that support primary
  selection, the default mouse bindings also copy into this separate buffer.
  To paste from it into WezTerm, use the middle mouse button or `SHIFT-INSERT`
  with the default bindings.

To configure your own bindings, see the [`CopyTo`](config/lua/keyassignment/CopyTo.md)
and [`PasteFrom`](config/lua/keyassignment/PasteFrom.md) actions.
