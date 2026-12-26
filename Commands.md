`lw.py [--hosts HOSTS] [--json] COMMAND`. `--hosts` names the registry file; the default is `$LABWRIGHT_HOME/hosts.json`. `--json` before the command prints `{"ok", "data", "error"}` for scripts, with exit code 0 or 1.

| Command | What it answers |
|---|---|
| `hosts` | the registry, validated |
| `status [--json]` | each host idle, busy, draining or down, with reasons (queue, loaded models, GPU load) |
| `where MODEL` | which host has a checkpoint, LoRA or Ollama tag |
| `pick --role ROLE [--model M] [--vram GB] [--batch]` | the host to run on, or the busy host to queue behind |
| `place --size GB [--role ROLE]` | which model stores keep the floor after a download |
| `kvfit [MODEL...] [--host H] [--budget GB]` | the largest context a model can have and still stay on the GPU |
| `bench MODEL... [--ctx N] [--save]` | tokens per second against a stored baseline |
| `bench MODEL --parallel 1,2,4` | how many jobs at once the host really serves |
| `free --host H [--apply]` | whether the models on a local host can be unloaded, and with `--apply` does it |
| `doctor` | status plus drift between the registry and the probes |

`ROLE` is one of `image`, `video`, `music`, `llm`, `train`.

Seven of the nine only read. `bench` loads a model, measures it and unloads it. `free` unloads models, and only with `--apply`.

The examples below are real output for a made-up pool: `gpu-box` with a 16 GB card, and `studio-mac`.

## hosts

```
python lw.py hosts
```

Prints the registry after checking it.

## status

```
python lw.py status
```

```
gpu-box: IDLE (ready)
  comfyui up  queue 0/0; cuda:0 NVIDIA GeForce RTX 4080
  ollama up  2 models; loaded embeddinggemma:latest gpu=100% ctx=2048
  gpu NVIDIA GeForce RTX 4080 1% load, 1.4/16.0 GB, 41 C, 18 W, 0 processes
  store E:/models free 612.4 GB
  - ollama holds embeddinggemma:latest (unloads in 4 min if unused): 0.6 GB, too small to count as busy
studio-mac: BUSY
  comfyui up  queue 1/2; mps
  ollama up  2 models
  - comfyui queue 1 running, 2 pending
```

The registry is a dated snapshot; the probe is the truth, so run this before calling a host free.

- Busy means that a queue has work, that Ollama has a model loaded, or that the graphics card is working. Models under 2 GB together do not count while the local card is quiet.
- `ready` is only for an idle host. A port that answers is not the same as a machine that can take work.
- `(degraded)` means that Ollama put part of a model on the processor, usually because the context is too large. Such a model runs several times slower; `kvfit` tells you which context fits.
- `draining` comes from the registry: the host finishes its work and gets nothing new.

A loaded model shows when it unloads by itself. "No expiry" means that it was loaded to stay, so waiting does not help:

```
gpu-box: BUSY (degraded)
  comfyui up  queue 0/0; cuda:0 NVIDIA GeForce RTX 4080
  ollama up  1 models; loaded qwen3:14b gpu=63% ctx=131072
  gpu NVIDIA GeForce RTX 4080 1% load, 14.2/16.0 GB, 41 C, 18 W, 0 processes
  store E:/models free 612.4 GB
  - degraded: CPU/GPU split (qwen3:14b 63% on GPU at ctx=131072); lower num_ctx or unload
  - ollama has loaded: qwen3:14b (no expiry: waiting does not unload it)
  - 14.2 of 16.0 GB VRAM held at 1% load (cached weights or a process); a big model may not fit until it unloads
```

## where

```
python lw.py where flux1-dev
```

Lists the hosts that have a model by that name.

## pick

```
python lw.py pick --role image
python lw.py pick --role video --vram 24
python lw.py pick --role llm --model qwen3:8b
python lw.py pick --role image --batch
```

The answer is one of three:

- `run`: the host to use. With `--batch`, every idle host, so the work can be split.
- `queue`: no capable host is idle; it names the busy one to queue behind and wait on.
- `none`: nothing capable is up, or every queue is full (`idle.max_pending` in the registry). Say so rather than switching to another source.

A loaded model blocks a render, which needs its memory, but not a text job, which can use the model or replace it. With a 9 GB model loaded on `gpu-box`, `pick --role image` says `queue` and `pick --role llm` says:

```
{
  "action": "run",
  "hosts": [
    "gpu-box"
  ],
  "why": "only a loaded model, which a text job can use or replace",
  "excluded": {},
  "notes": [
    "gpu-box: shared, ollama has loaded: qwen3:14b (unloads in 4 min if unused)",
    "gpu-box: shared, 10.4 of 16.0 GB VRAM held at 1% load (cached weights or a process); a big model may not fit until it unloads"
  ]
}
```

`--vram` leaves out hosts whose card is too small and adds a note when too little memory is free right now.

## place

```
python lw.py place --size 24
python lw.py place --size 12 --role image
```

Lists every store with its free space, the free space after the download and `ok` when that stays at or above `floor_gb`. Remote stores use the dated `free_gb` from the registry; `ok: null` means unknown, so measure before downloading. It never downloads; check the model's licence and gating first.

## kvfit

```
python lw.py kvfit llama3.1:8b
```

```
gpu-box llama3.1:8b: kv=128.0 KiB/token base=5.46 GB (estimate) fit ctx=65536 -> 14.32 GB of 14.5 GB budget
```

Predicts how much memory a longer context takes and names the largest one that stays on the card. Without a model it looks at the ones that are loaded. `--budget` sets the memory to plan for; the default of 14.5 GB suits a 16 GB card. Since 0.9.0 it counts a quantized cache (`OLLAMA_KV_CACHE_TYPE` on the server): give the type with `--kv q8_0`, or as `kv_cache` for the host in the registry. In our test an 8B model went from 32768 to 65536 tokens that way.

## bench

```
python lw.py bench llama3.1:8b --save
```

```
gpu-box llama3.1:8b ctx=4096: decode 79.7 tok/s, prefill 3729 tok/s (711 prompt tokens), gpu=100% -> new
```

`--save` stores the result as the baseline, in `bench.json` beside your registry. A later run compares itself with it:

```
gpu-box llama3.1:8b ctx=4096: decode 31.2 tok/s, prefill 3729 tok/s (711 prompt tokens), gpu=100% -> slow (baseline 79.7)
```

- `ok`: within 20% of the baseline (`--tol` changes that). `new`: no baseline yet.
- `slow`: writing speed fell by more than that. Look for a driver or Ollama update, heat, or another program on the card.
- `spill`: part of the model is not on the card. Lower the context with `--ctx`.

It refuses while another model is loaded, because the two would disturb each other. `--force` runs it anyway.

### How many jobs at once

```
python lw.py bench llama3.1:8b --parallel 1,2,4
```

Twenty text jobs for one Ollama host: is it faster to send several at once? A server with one slot only queues the rest, and from outside that looks the same. `--parallel` sends one mixed batch of short and long prompts at each level and measures the whole host. Level 1 runs twice, first and last, so that a gain has to beat the noise between them.

- `serial`: send one job at a time. More at once brings no clear gain, and each job waits longer for its first word.
- `parallel`: it names how many to send.
- `noisy`: the two runs of level 1 differ by more than 30%. Run it again.
- `spill`: part of the model is not on the card.
- `failed`: no usable comparison.

A true gain near 1.2 times can be missed, above all with short answers. It takes a few minutes of the card's time and stores no baseline. It refuses while any model is loaded; with `--force` a loaded model keeps its context length and its unload time. New in 0.8.0.

## free

```
python lw.py free --host gpu-box
```

Says whether the models on a local host can be unloaded, and does nothing yet. It refuses while a queue has work, while the card is busy or while another program holds graphics memory. If it agrees, `--apply` unloads the Ollama models and then asks ComfyUI to free its memory. The programs keep running.

## doctor

```
python lw.py doctor
```

Runs `status` and compares the registry with what ComfyUI and `nvidia-smi` report. Run it on a new machine, after a hardware change, or when results look odd.
