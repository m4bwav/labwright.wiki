**Can labwright start or stop a job?**
No. Queueing, waiting on, stopping or restarting a server is the caller's job, and another session's server is never stopped or restarted. The most it does is unload models, with [`free --apply`](Commands#free), and only when nothing else is running.

**Where do my host names and addresses go?**
In `hosts.json` under `LABWRIGHT_HOME`, outside the repository. Nothing that names your machines belongs in the plugin's files.

**What does the leak test do?**
`tests/test_leak.py` reads `leak-terms.txt` from `LABWRIGHT_HOME` and fails if any tracked file contains one of those terms. Without that folder it skips.

**How do I run the tests?**
`python -m unittest discover -s tests` from the repository root. No network is needed: a local fake server plays ComfyUI and Ollama.

**Why does `pick` say `queue`?**
Every host that can do the role is busy. Queue behind the named host and wait, rather than stopping its work. If the reason is a model with "no expiry", waiting does not help: ask whoever loaded it, or use [`free`](Commands#free).

**The card is quiet, so why is the host busy?**
Ollama still holds a model of 2 GB or more. It leaves by itself a few minutes after the last request, and `status` says when. A text job does not have to wait for that: `pick --role llm` sends it there.

**Can Ollama fill my disk?**
On a Mac with Apple silicon it can take a good part of it. Since 0.40.22 it keeps old conversations on disk for a day, up to 10% of the whole disk. `OLLAMA_KV_CACHE_DISK_SIZE` sets another limit; see [Ollama's FAQ](https://docs.ollama.com/faq#how-do-i-control-the-mlx-conversation-cache).

**Why is `ok` null in `place`?**
The store is remote and its free space comes from a dated registry figure. Measure the disk before downloading.

**Which other plugins sit next to it?**
comfyui-gen runs image and video jobs, local-delegate sends text work to Ollama, and quirkwright handles process ids and wait loops.
