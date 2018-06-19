The protocol between brickman (the UI on ev3dev) and lab.py (the service in the background) has some usability issues (see [#30](https://github.com/OpenRoberta/robertalab-ev3dev/issues/30)). Below we document the status quo and discuss some options to move forward.

# current protocol
![communication protocol](https://github.com/OpenRoberta/robertalab-ev3dev/blob/develop/docs/protocol_old.png)

What is the issue? We're returning the code to the 'brickman ui', before we know that the 'connector thread' has successfully connected to the server and registered.

# fix attempt 1
