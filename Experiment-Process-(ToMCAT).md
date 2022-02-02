# Set up

This is a direct guide for the University of Arizona ToMCAT project. If you are not part of the University of Arizona ToMCAT project, read the [in-depth guide](https://github.com/ml4ai/tomcat-baseline-tasks/wiki/Experiment-Process) instead for more information.

## Tips

To paste a command to ToM computer's terminal, click on ToM computer's terminal and hit `ctrl shift v`.

To copy a command to a clipboard, highlight the command and hit `command c`. To paste a command to iMac's terminal, click on the iMac's terminal and hit `command v`.

## Start server-side application

The server-side application must run **BEFORE** launching client-side application.

Launch the server application by typing the following commands on the ToM computer's terminal
```bash
cd ~/Desktop/tomcat-baseline-tasks && python3 run_server.py -p 6060
```

## Start client-side application

**IMPORTANT:** Launch the client-side application **AFTER** launching the server-side application.

On each participant's iMac's terminal (e.g., on Lion, Tiger, and/or Leopard iMacs), launch the client application by typing the following command on the iMac's terminal
```bash
cd ~/Desktop/tomcat-baseline-tasks && python3 run_client.py -p 6060 -n <participant_id>
```
where `<participant_id>` is the ID of the participant.

**IMPORTANT:** each `<participant_id>` must be **UNIQUE** during the experiment.

**FOR EXAMPLE:**
```bash
cd ~/Desktop/tomcat-baseline-tasks && python3 run_client.py -p 6060 -n 01234
```

Verify that the client-side program has successfully connected to the server by checking the terminal on ToM computer for the following messages
```bash
Sending replies to [<client_local_ip>, <client_port>]
Receiving commands from [<participant_id>, <client_local_ip>, <client_port>]
```

# Run the experiment

**IMPORTANT:** The experiment must have at least 2 participants and at most 3 participants.

**IMPORTANT:** Once a task has started, the whole process must be completed. There is no way to go to a specific point in the experiment process. If a problem occurs, please restart the experiment process from the beginning.

*Note: the message `[INFO] JSON failed to decode message` will occasionally be printed on ToM computer's terminal. This is a normal and expected behavior that is caused by the network transmitting incomplete data packages, and can be safely ignored. However, if this message is printed continuously (i.e., every line on the terminal), please go to [trouble shoot page](https://github.com/ml4ai/tomcat-baseline-tasks/wiki/Trouble-Shooting) to handle this problem.*

## Finger tapping task

Tell the participants to follow the instructions on the iMacs.

ToM computer's terminal displays the message `[INFO] Client <participant_name> is ready` when an iMac shows the wait-for-experimenter message `Please wait for the experimenter for further instructions` on the monitor.

Once all participants are ready (i.e., all participants are waiting for the experimenter for further instructions), type the command `close` into the ToM computer's terminal. This will advance all iMacs to the finger tapping task.

The message `[STATUS] Establishing connections` is printed on ToM computer's terminal when the finger tapping task ends.

## Individual affective task

Tell the participants to follow the instructions on the iMacs.

ToM computer's terminal displays the message `[INFO] Client <participant_name> is ready` when an iMac shows the wait-for-experimenter message `Please wait for the experimenter for further instructions` on the monitor.

Once all participants are ready (i.e., all participants are waiting for the experimenter for further instructions), type the command `close` into the ToM computer's terminal. This will advance all iMacs to the individual affective task.

The message `[STATUS] Establishing connections` is printed on the server terminal when the individual affective task ends.

## Team affective task

Tell the participants to follow the instructions on the iMacs.

ToM computer's terminal displays the message `[INFO] Client <participant_name> is ready` when an iMac shows the wait-for-experimenter message `Please wait for the experimenter for further instructions` on the monitor.

Once all participants are ready (i.e., all participants are waiting for the experimenter for further instructions), type the command `close` into the ToM computer's terminal. This will advance all iMacs to the team affective task.

The message `[STATUS] Establishing connections` is printed on the ToM computer's terminal when the team affective task ends.

## Competitive ping pong task

Tell the participants to follow the instructions on the iMacs.

**IMPORTANT:** If there are **ODD** number of participants, an experimenter must join the competitive ping pong task. Type the following commands on Cheetah iMac's terminal and keep an experimenter on the Cheetah iMac to participate in the competitive ping pong task.
```bash
cd ~/Desktop/tomcat-baseline-tasks && python3 run_client_experimenter.py -p 6060 -n 00000
```

ToM computer's server terminal displays the message `[INFO] Client <participant_name> is ready` when an iMac shows the wait-for-experimenter message `Please wait for the experimenter for further instructions` on the monitor.

Once all participants are ready (i.e., all participants are waiting for the experimenter for further instructions), type the command `close` into the ToM computer's terminal. This will advance all iMacs to the competitive ping pong task.

The message `[STATUS] Establishing connections` is printed on ToM computer's terminal when the competitive ping pong task ends.

## Cooperative ping pong task

Tell the participants to follow the instructions on the iMacs.

Launch the ping pong AI program ToM computer, on a **DIFFERENT** terminal
```bash
cd ~/Desktop/tomcat-baseline-tasks && python3 run_client_ai.py -p 6060
```

ToM computer's server terminal displays the message `[INFO] Client <participant_name> is ready` when an iMac shows the wait-for-experimenter message `Please wait for the experimenter for further instructions` on the monitor.

Once all participants are ready (i.e., all participants are waiting for the experimenter for further instructions), type the command `close` into the ToM computer's terminal. This will advance all iMacs to the cooperative ping pong task.

The message `[STATUS] Establishing connections` is printed on ToM computer's terminal when the cooperative ping pong task ends. Type the command `close` in ToM computer's terminal to exit the server-side program.