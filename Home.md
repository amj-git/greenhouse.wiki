# greenhouse
Greenhouse temperature logger and control system.  Kivy GUI.  For Raspberry Pi Hardware.  Includes Flask-based web server for results.
## Status
Fully functional including logging of all sensors, control of sprinkler, heater and grow lighting.
Basic web server in place, including live monitoring of status and access to historic data via a graph.  HTTP access only (no HTTPS yet).

Works on Raspberry Pi with simulated or real sensors.  Works in Windows with simulated sensors only (for faster development of GUI)

## Installation

Tested on RPI 3b.

Dependencies: Kivy, Flask (included with noobs).

Copy the project into a folder on the pi.

First start the pigpio daemon with "sudo pigpiod" then run the program with "python3 gh_gui.py"

# Software

## SW Architectural Overview

Top level SW Architecture shown below.

![Image of Greenhouse System Architecture](https://github.com/amj-git/greenhouse/blob/master/doc/Greenhouse%20Application%20Architecture.png)

There are two processes:-
* gh_main represents the main process, containing the kivy GUI
* gh_io is a process that handles interface with the HW (reading sensors, writing to GPIOs)

The processes were split instead of using threads to attempt to reduce interference between the GUI and HW access.  The split processes also potentially allow the app to be split into a client/server structure in future.

### gh_io process

The gh_io process contains the following threads:-
* IO threads.  These do IO operations periodically.  There is generally one of these per sensor.  Each thread can output multiple output parameters on each heartbeat.  The threads run asynchronously.
* gh_io main loop.  This picks up the outputs from the threads and processes it.

IO threads are interfaced to the main loop via the internal queue local_io_q

A local copy of the last "N" parameter outputs is kept in the "IO Buffer".  It is written only by the main loop and read only by the IO threads.  A lock is used to protect the data during read/write.  This allows any thread to read the recent outputs from any other thread.  This is to allow implementation of controllers - e.g. a thread can control a window or sprinkler based on the status of temperature and moisture sensors.

"IO params" is a conceptual store of runtime-changeable parameters that affect the threads.  _This is not implemented yet_, and may change to another mechanism.

### gh_main process
gh_main starts up as a kivy app.  This app creates a gh_io_dispatcher object, which inherits from (and starts) a gh_db object.

gh_db is called so as one of it's jobs is saving data to a file ("database") for record keeping.  It also provides an interface to the file to allow previous records to be read.  gh_db logs new data in the database and passes it on to the app.  The actual database access is implemented by [gh_db_manager](https://github.com/amj-git/greenhouse/wiki/Database).

gh_io_dispatcher runs a kivy clock which periodically polls the queue gh_ev_q for events from the IO.  This dispatches events which can be picked up by the rest of the GUI.

The gh_ev_q is filled by the thread gh_mon, which is launched by gh_db.  gh_mon continually monitors the queue io_q for events, and passes them to gh_ev_q.  io_q is created by the gh_db object.
gh_db creates the gh_io process, and passes it the io_q, on which it places it's output events.
gh_io is controlled via the pipe io_ctrl.  This bi-directional pipe allows communication with the gh_io main loop to query and change info about the io threads.

The system is shut down by sending a message in io_ctrl.

### Latencies

The IO Threads run with a particular periodicity and should be pretty accurate.
The gh_io main loop is tight, unless it has processing to do for io_ctrl commands.  This will cause a delay before the data is transfered to io_q.
The gh_mon thread is tight.
The gh_io_dispatcher clock is defined in that file e.g. 200ms.  If this clock is slow, it will delay receiving events until the next clock, then a batch of them will come in at once.
None of this should be a big deal for thermal systems with slow time constants.

## Widgets
Kivy Widgets used in app

| Name        | Description           |
|----------|-----------|
|gh_io_dispatcher|Event Dispatcher Widget for events received from gh_io|
|[gh_io_status_grid](https://github.com/amj-git/greenhouse/wiki/gh_io_status_grid)|Table to display live data received from gh_io|

# Hardware

[Hardware Pinout](https://github.com/amj-git/greenhouse/wiki/pinout)
