# labwright

labwright lets an agent read your local AI servers (ComfyUI, Ollama and similar) as one pool. It answers four questions: which host is up, idle or busy; where a model lives; which host should take a job, or which busy one to queue behind; and which drive can take a download while keeping a free-space floor.

It only reads. `lw.py` sends HTTP GET requests and runs local read commands (`nvidia-smi` queries, disk usage). It never submits, cancels, unloads, restarts or downloads anything. Running the job is the agent's or another plugin's work.

- [Getting started](Getting-Started): install, the registry, the first `doctor` run
- [Commands](Commands): every `lw.py` command with examples
- [FAQ](FAQ)
- [Versions](Versions)

Current release: 0.2.0. Python 3.10 or later, standard library only.
