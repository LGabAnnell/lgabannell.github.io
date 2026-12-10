```bash
# Full reference: https://sw.kovidgoyal.net/kitty/conf/
# Useful commands:
#   kitty +list-fonts          list available fonts
#   kitty +kitten themes       interactive color theme picker
#   kitty --debug-config       show effective config and any parse errors

# ---------------------------------------------------------------------------
# Font
# ---------------------------------------------------------------------------
font_family      Hack
# bold_font        auto
# italic_font      auto
# bold_italic_font auto
font_size        11.0
# adjust_line_height 0
# adjust_column_width 0

# ---------------------------------------------------------------------------
# Colors
# ---------------------------------------------------------------------------
# Run `kitty +kitten themes` to pick a theme interactively, or uncomment one:
# include /usr/share/kitty/themes/OneDark.conf
foreground       #cdd6f4
background       #1e1e2e
selection_foreground #1e1e2e
selection_background #cdd6f4
cursor           #f5e0dc
cursor_text_color #1e1e2e
url_color        #89b4fa
# Pick individual colors with `kitty +kitten themes --colorpicker` or edit here:
# color0  #45475a
# color1  #f38ba8
# ...
# color15 #a6adc8
# active_tab_foreground   #1e1e2e
# active_tab_background   #cba6f7
# inactive_tab_foreground #6c7086
# inactive_tab_background #313244

# ---------------------------------------------------------------------------
# Window layout
# ---------------------------------------------------------------------------
window_padding_width 6
# window_margin_width 0
background_opacity 1.0
# remember_window_size yes
# initial_window_width  100c
# initial_window_height 30c
# Border around each split window; the focused one gets active_border_color.
active_border_color   #00ff00
inactive_border_color #ff0000
window_border_width   2pt
draw_minimal_borders  no
# Also draw borders when only a single window is visible (no splits):
draw_window_borders_for_single_window yes
hide_window_decorations yes
# Single window per OS window; kitty tabs/windows live inside.
confirm_os_window_close 0

# ---------------------------------------------------------------------------
# Tabs
# ---------------------------------------------------------------------------
tab_bar_style powerline
# tab_bar_style slant
# tab_bar_style fade
# tab_bar_style hidden
tab_powerline_style slanted
# tab_bar_margin_width 0.0
# tab_bar_min_tabs 2
active_tab_foreground   #1e1e2e
active_tab_background   #cba6f7
inactive_tab_foreground #6c7086
inactive_tab_background #313244
# tab_title_template "{fmt.fg.red}{bell_symbol}{activity_symbol}{fmt.fg.tab}{title}"

# ---------------------------------------------------------------------------
# Scrolling and mouse
# ---------------------------------------------------------------------------
scrollback_lines 5000
scrollback_pager less --chop-long-lines --RAW-CONTROL-CHARS +INPUT_LINE_NUMBER
mouse_hide_wait 3.0
# Click URL to open in browser:
open_url_with default
# url_color #89b4fa (see Colors)
# Click modifier for selection:
# mouse_map ctrl+shift+left release grabbed,ungrabbed mouse_click_url_or_select

# ---------------------------------------------------------------------------
# Cursor and bell
# ---------------------------------------------------------------------------
cursor_shape block
cursor_blink_interval 0
# cursor_beam_thickness 1.5
# cursor_underline_thickness 2.0
enable_audio_bell no
bell_on_tab "🔔 "
# visual_bell_duration 0.0

# ---------------------------------------------------------------------------
# Keyboard shortcuts
# ---------------------------------------------------------------------------
# Defaults already include: ctrl+shift+c/v copy/paste, ctrl+shift+t new tab,
# ctrl+shift+enter new window, ctrl+shift+tab switch tab, ctrl+shift+ +/- zoom.
# Add your own below, e.g.:
# Splits: ctrl+shift+9 = window below (horizontal divider), ctrl+shift+8 = window beside
map ctrl+shift+9 launch --location=hsplit --cwd=current
map ctrl+shift+8 combine : goto_layout splits : launch --location=vsplit --cwd=current
# Pane navigation: cycle through open panes (windows)
map ctrl+tab next_window
map ctrl+shift+tab previous_window
# map ctrl+shift+o        new_os_window
# map ctrl+shift+d         close_window
# map ctrl+shift+f         launch --type=os-window --stdin-source=@screen_scrollback less +G
# map ctrl+shift+u         unicode_input
# map f1                   kitty_mod
# Full list of actions: https://sw.kovidgoyal.net/kitty/actions/

# ---------------------------------------------------------------------------
# Shell integration (automatic prompt marks, cwd, remote editing)
# ---------------------------------------------------------------------------
shell_integration no-cursor

# ---------------------------------------------------------------------------
# Performance / misc
# ---------------------------------------------------------------------------
# repaint_delay 10
# input_delay 3
# sync_to_monitor yes
# enable_audio_bell no
# term xterm-kitty
# Allow programs in the terminal to read/write clipboard (OSC 52):
# clipboard_control write-clipboard write-primary no-append
# Startup session: launch a shell by default; use --session file for layouts.
# startup_session ~/.config/kitty/session.conf
```
