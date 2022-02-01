# Set up

This is an in-depth guide to setting up ToMCAT baseline tasks program. If you are part of the University of Arizona ToMCAT project, read the [direct guide](https://github.com/ml4ai/tomcat-baseline-tasks/wiki/Experiment-Process-(ToMCAT)) instead for direct instructions.

## Start server-side application

The server-side application must run **BEFORE** launching client-side application. Launch the server application with
```bash
python3 run_server.py -a <ip-address> -p <port>
```
where `<ip-address>` is the local IPv4 address of the host computer, and `<port>` can be any available port on the host computer. Optionally, `-h` flag can be included to show the help menu.

**FOR EXAMPLE:**
```bash
python3 run_server.py -a 192.168.0.24 -p 6060
```

**IMPORTANT:** Ensure that both port and port + 1 (e.g., 6060 and 6061) are both available on the computer that hosts the server-side application. The server application uses two channels to communicate with each client.

The `-a <ip-address>` option can be omitted. The application will use the default IP address specified by `DEFAULT_SERVER_ADDR` in `common/config.py`.

**FOR EXAMPLE:**
```bash
python3 run_server.py -p 6060
```

To get the help menu, use the flag `-h`
```bash
python3 run_server.py -h
```

## Start client-side application

**IMPORTANT:** Launch the client-side application **AFTER** launching the server-side application. 

Launch the client application with
```bash
python3 run_client.py -a <ip-address> -p <port> -n <name>
```
where `<ip-address>` is the local IPv4 address of the *host computer* that runs the server-side application (not to be mistaken for the IPv4 address of the computer that runs the client-side application), `<port>` is the port that the server-side application uses on the host computer, and `<name>` is the name to be assigned to the client. Optionally, `-h` flag can be included to show the help menu.

**IMPORTANT:** all client-side program `<name>` must be **UNIQUE**.

**FOR EXAMPLE:**
```bash
python3 run_client.py -a 192.168.0.24 -p 6060 -n participant_XXXXX
```

Similarly, the `-a <ip-address>` option can be omitted. The application will use the default IP address specified by `DEFAULT_SERVER_ADDR` in `common/config.py`.

**FOR EXAMPLE:**
```bash
python3 run_client.py -p 6060 -n participant_XXXXX
```

To get the help menu, use the flag `-h`
```bash
python3 run_client.py -h
```

*Note: the same `<ip-address>` and `<port>` parameters must be used when launching the server-side application and the client-side application, because they are IPv4 address and ports of the computer that hosts the server-side application.*

Verify that the client-side program has successfully connected to the server by checking the terminal on the server computer for the message
```bash
Sending replies to [<client_local_ip>, <client_port>]
Receiving commands from [<client_local_ip>, <client_port>]
```

# Run the experiment

**IMPORTANT:** The experiment must have at least 2 participants and at most 3 participants.

**IMPORTANT:** Once a task has started, the whole process must be completed. There is no way to go to a specific point in the experiment process. If a problem occurs, please restart the experiment process from the beginning.

*Note: the message `[INFO] JSON failed to decode message` will occasionally be printed on the server terminal. This is a normal and expected behavior that is caused by the network transmitting incomplete data packages, and can be safely ignored. However, if this message is printed continuously (i.e., taking up the whole screen), please go to [trouble shoot page](https://github.com/ml4ai/tomcat-baseline-tasks/wiki/Trouble-Shooting) to handle this problem.*

## Finger tapping task

Follow the instructions on the client-side program until the message `Please wait for the experimenter for further instructions` shows on the monitor.

Server terminal displays the message `[INFO] Client <participant_name> is ready` when a client-side program has reached the wait-for-experimenter message above.

Once all participants are ready, type the command `close` into the server terminal that hosts the server-side program. This will advance all client-side programs to the finger tapping task.

The message `[STATUS] Establishing connections` is printed on the server terminal when the finger tapping task ends.

## Individual affective task

Similar to the finger tapping task, follow the instructions on the client-side program until the message `Please wait for the experimenter for further instructions` shows on the monitor.

Server terminal displays the message `[INFO] Client <participant_name> is ready` when a client-side program has reached the wait-for-experimenter message above.

Once all participants are ready, type the command `close` into the server terminal that hosts the server-side program. This will advance all client-side programs to the individual affective task.

The message `[STATUS] Establishing connections` is printed on the server terminal when the individual affective task ends.

## Team affective task

Similar to the individual affective task, follow the instructions on the client-side program until the message `Please wait for the experimenter for further instructions` shows on the monitor.

Server terminal displays the message `[INFO] Client <participant_name> is ready` when a client-side program has reached the wait-for-experimenter message above.

Once all participants are ready, type the command `close` into the server terminal that hosts the server-side program. This will advance all client-side programs to the team affective task.

The message `[STATUS] Establishing connections` is printed on the server terminal when the team affective task ends.

## Competitive ping pong task

Follow the instructions on the client-side program until the message `Please wait for the experimenter for further instructions` shows on the monitor.

If there are odd number of participants, launch the client-side experimenter program
```bash
python3 run_client_experimenter.py -a <ip-address> -p <port> -n <experimenter_name>
```
where `<ip-address>` is the local IPv4 address of the host computer, and `<port>` can be any available port on the host computer. Optionally, `-h` flag can be included to show the help menu.

**FOR EXAMPLE:**
```bash
python3 run_client_experimenter.py -a 192.168.0.24 -p 6060 -n experimenter_XXXXX
```

The `-a <ip-address>` option can be omitted. The application will use the default IP address specified by `DEFAULT_SERVER_ADDR` in `common/config.py`.

**FOR EXAMPLE:**
```bash
python3 run_client_experimenter.py -p 6060 -n participant_XXXXX
```
then follow the instructions on the client-side experimenter program until the message `Please wait for the experimenter for further instructions` shows on the monitor.

Server terminal displays the message `[INFO] Client <participant_name> is ready` when a client-side program has reached the wait-for-experimenter message above.

Once all participants are ready, type the command `close` into the server terminal that hosts the server-side program. This will advance all client-side programs to the competitive ping pong task.

The message `[STATUS] Establishing connections` is printed on the server terminal when the competitive ping pong task ends.

## Cooperative ping pong task

Follow the instructions on the client-side program until the message `Please wait for the experimenter for further instructions` shows on the monitor.

Launch the ping pong AI program on any computer's terminal. That computer must be connected to the same network as server-hosting computer
```bash
python3 run_client_ai.py -a <ip-address> -p <port> -n <ai_name>
```
where `<ip-address>` is the local IPv4 address of the host computer, `<port>` can be any available port on the host computer, and the AI name option `<ai_name>` **MUST** include the word `ai`. Optionally, `-h` flag can be included to show the help menu.

**FOR EXAMPLE:**
```bash
python3 run_client_ai.py -a 192.168.0.24 -p 6060 -n ai_XXXXX
```

The `-a <ip-address>` option can be omitted. The application will use the default IP address specified by `DEFAULT_SERVER_ADDR` in `common/config.py`. 

Furthermore, the `-n <ai_name>` option can be omitted. The application will use the default name `ai`.

**FOR EXAMPLE:**
```bash
python3 run_client_ai.py -p 6060
```
then follow the instructions on the client-side experimenter program until the message `Please wait for the experimenter for further instructions` shows on the monitor.

Server terminal displays the message `[INFO] Client <participant_name> is ready` when a client-side program has reached the wait-for-experimenter message above.

Once all participants are ready, type the command `close` into the server terminal that hosts the server-side program. This will advance all client-side programs to the cooperative ping pong task.

The message `[STATUS] Establishing connections` is printed on the server terminal when the cooperative ping pong task ends. Type the command `close` in the server terminal that hosts the server-side program to exit the server-side program.