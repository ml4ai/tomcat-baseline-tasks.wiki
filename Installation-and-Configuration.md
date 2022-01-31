# Install necessary packages

With `pip`

```bash
pip3 install -r requirements.txt
```

**OR** with `conda`

```bash
conda install --file requirements.txt
```

# Configuration

Open `config.py` file

## Set screen resolution

Set monitor width to variable `CLIENT_WINDOW_WIDTH` and monitor height to variable `CLIENT_WINDOW_HEIGHT`.

For example: most Linux and Windows monitors have resolution `CLIENT_WINDOW_WIDTH = 1920` and `CLIENT_WINDOW_HEIGHT = 1080`. Mac monitors have resolution `CLIENT_WINDOW_WIDTH = 2560` and `CLIENT_WINDOW_HEIGHT = 1440`.

## (Optional) Set default server local IPv4 address

Set default server local IPv4 address to `DEFAULT_SERVER_ADDR` to eliminate the needs for specifying server IPv4 address when launch server and client-side applications.

For example: set server local IPv4 address to `DEFAULT_SERVER_ADDR = "192.168.0.5"`. Make sure to enclose the address in double quotes `""` to make it a string datatype.

## (Optional) Set update rate

Adjust `UPDATE_RATE` according to hardware capabilities. If the network has trouble catching up with transmitting or the computers have trouble with data processing speed, set update rate lower. If both the network and the computers can transmit and process data with no trouble, then increase the update rate for smoother and better experience.

## (Optional) Set blank screen timer

Set blank screen timer (in milliseconds) `BLANK_SCREEN_COUNT_DOWN_MILLISECONDS` to adjust the amount of time the client-side program displays a blank screen between tasks.
