# labwright

labwright lets an agent read your local AI servers (ComfyUI, Ollama and similar) as one pool. It answers four questions: which host is up, idle or busy; where a model lives; which host should take a job, or which busy one to queue behind; and which drive can take a download while keeping a free-space floor.

It reads: HTTP GET requests and local read commands (`nvidia-smi` queries, disk usage). It never submits, cancels, restarts or downloads anything. Running the job is the agent's or another plugin's work. Two commands do more, and only when you ask for them: `free --apply` unloads models when nothing else is running, and `bench` loads a model, measures its speed and unloads it.

- [Getting started](Getting-Started): install, the registry, the first `doctor` run
- [Commands](Commands): every `lw.py` command with examples
- [Command list](Command-List): every command of `lw.py` 0.8.0 with its options, from the tool's own help.
- [FAQ](FAQ)
- [Versions](Versions)

Current release: 0.7.2. Python 3.10 or later, standard library only.
