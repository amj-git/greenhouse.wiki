# greenhouse
Greenhouse temperature logger and control system.  Kivy GUI.  For Raspberry Pi Hardware.
## Status
Early Work-In-Progress.  Basic structures in place.
GUI displaying sensor values can be run up with "python3 gh_io_dispatcher.py"

#Software
## SW Architectural Overview
Top level SW Architecture shown below.

![Image of Greenhouse System Architecture](https://github.com/amj-git/greenhouse/blob/master/doc/Greenhouse%20Application%20Architecture.png)

## Widgets
Kivy Widgets used in app

| Name        | Description           |
|----------|-----------|
|gh_io_dispatcher|Event Dispatcher Widget for events received from gh_io|
|[gh_io_status_grid](https://github.com/amj-git/greenhouse/wiki/gh_io_status_grid)|Table to display live data received from gh_io|

# Hardware
To be written
