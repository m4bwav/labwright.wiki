# FAQ

**Can labwright start or stop a job?**
No. It only reads. Queueing, waiting on, stopping or restarting a server is the caller's job, and another session's server is never stopped or restarted.

**Where do my host names and addresses go?**
In `hosts.json` under `LABWRIGHT_HOME`, outside the repository. Nothing that names your machines belongs in the plugin's files.

**What does the leak test do?**
`tests/test_leak.py` reads `leak-terms.txt` from `LABWRIGHT_HOME` and fails if any tracked file contains one of those terms. Without that folder it skips.

**How do I run the tests?**
`python -m unittest discover -s tests` from the repository root. No network is needed: a local fake server plays ComfyUI and Ollama.

**Why does `pick` say `queue`?**
Every host that can do the role is busy. Queue behind the named host and wait, rather than stopping its work.

**Why is `ok` null in `place`?**
The store is remote and its free space comes from a dated registry figure. Measure the disk before downloading.

**Which other plugins sit next to it?**
comfyui-gen runs image and video jobs, local-delegate sends text work to Ollama, and quirkwright handles process ids and wait loops.
