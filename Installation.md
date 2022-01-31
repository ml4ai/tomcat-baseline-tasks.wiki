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
