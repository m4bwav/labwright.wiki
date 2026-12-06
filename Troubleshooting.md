Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `lw.py` starts.** The Python is older than 3.10. Install a newer one.
- **`No such file or directory` for `lw.py`.** Give the full path to the script inside the plugin folder, or `cd` to that folder first.
- **`LABWRIGHT_HOME` is not set** or **`hosts.json` not found.** Make the folder, set the variable and copy `hosts.example.json` into it, as in [Getting started](Getting-Started#write-the-registry).

## Hosts and services

- **No GPU numbers for a local host.** `lw.py` reads them with `nvidia-smi`, which comes with the NVIDIA driver. Install the driver from <https://www.nvidia.com/Download/index.aspx>, then check with `nvidia-smi`.
- **A service shows as down.** labwright only reads; it never starts ComfyUI or Ollama. Start the service on that host and check the URL in `hosts.json`, then run `python lw.py doctor`.
