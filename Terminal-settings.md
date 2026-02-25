`gnome-terminal` seems to work well for me, with the following settings:

* DejaVu Sans Mono 10pt
* "Grey on black" or "White on black" color scheme (which one I prefer depends on the monitor)
* "Rxvt" color palette
* Check "show bold text in bright colors"
* Uncheck "show scrollbar"

When using certain terminal emulators, such as `alacritty` or `foot`, you may be unable to click
on interactable elements. In this case, adding `export TERM=xterm-256color` to wherever you export
your environment variables (ie: .bashrc or .zshrc) should help fix this issue.

Feel free to edit this page with other recommended terminal programs/settings that work well with Swarm.