<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `lw.py` 0.8.0, printed from the tool's own help.

| command | what it does |
|---|---|
| [`hosts`](#hosts) | the registry of servers, checked |
| [`status`](#status) | each server idle, busy, draining or down, with the reason |
| [`where`](#where) | which server has a model |
| [`pick`](#pick) | the server to run on now, or the busy one to queue behind |
| [`place`](#place) | which model folders keep enough free space after a download |
| [`doctor`](#doctor) | status, and where the registry and the servers disagree |
| [`free`](#free) | guarded: unload Ollama models, then ComfyUI free-memory (lw\_free.py) |
| [`kvfit`](#kvfit) | predicted max num\_ctx at 100% GPU per loaded or named Ollama model (lw\_kvfit.py) |
| [`bench`](#bench) | guarded: decode/prefill tok/s per Ollama model vs a stored baseline (lw\_bench.py) |

## Options for every command

```text
usage: lw.py [-h] [--hosts HOSTS] [--json]
             {hosts,status,where,pick,place,doctor,free,kvfit,bench} ...

labwright: the user's local AI servers (ComfyUI, Ollama) as one read-only pool.

positional arguments:
  {hosts,status,where,pick,place,doctor,free,kvfit,bench}
    hosts               the registry of servers, checked
    status              each server idle, busy, draining or down, with the reason
    where               which server has a model
    pick                the server to run on now, or the busy one to queue behind
    place               which model folders keep enough free space after a download
    doctor              status, and where the registry and the servers disagree
    free                guarded: unload Ollama models, then ComfyUI free-memory (lw_free.py)
    kvfit               predicted max num_ctx at 100% GPU per loaded or named Ollama model
                        (lw_kvfit.py)
    bench               guarded: decode/prefill tok/s per Ollama model vs a stored baseline
                        (lw_bench.py)

options:
  -h, --help            show this help message and exit
  --hosts HOSTS         registry file (default $LABWRIGHT_HOME/hosts.json)
  --json                print {"ok", "data", "error"} for any subcommand; exit 0 ok, 1 not
```

## hosts

The registry of servers, checked

<details><summary>Usage and options</summary>

```text
usage: lw.py hosts [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## status

Each server idle, busy, draining or down, with the reason

<details><summary>Usage and options</summary>

```text
usage: lw.py status [-h] [--json]

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## where

Which server has a model

<details><summary>Usage and options</summary>

```text
usage: lw.py where [-h] model

positional arguments:
  model

options:
  -h, --help  show this help message and exit
```

</details>

## pick

The server to run on now, or the busy one to queue behind

<details><summary>Usage and options</summary>

```text
usage: lw.py pick [-h] --role {image,video,music,llm,train} [--model MODEL] [--vram VRAM]
                  [--batch]

options:
  -h, --help            show this help message and exit
  --role {image,video,music,llm,train}
  --model MODEL
  --vram VRAM
  --batch
```

</details>

## place

Which model folders keep enough free space after a download

<details><summary>Usage and options</summary>

```text
usage: lw.py place [-h] --size SIZE [--role {image,video,music,llm,train}]

options:
  -h, --help            show this help message and exit
  --size SIZE
  --role {image,video,music,llm,train}
```

</details>

## doctor

Status, and where the registry and the servers disagree

<details><summary>Usage and options</summary>

```text
usage: lw.py doctor [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## free

Guarded: unload Ollama models, then ComfyUI free-memory (lw\_free.py)

<details><summary>Usage and options</summary>

```text
usage: lw.py free [-h] --host HOST [--apply]

options:
  -h, --help   show this help message and exit
  --host HOST
  --apply      act; without it only the guard verdict is printed
```

</details>

## kvfit

Predicted max num\_ctx at 100% GPU per loaded or named Ollama model (lw\_kvfit.py)

<details><summary>Usage and options</summary>

```text
usage: lw.py kvfit [-h] [--host HOST] [--budget BUDGET] [--kv {f16,q8_0,q4_0}] [--json] [model ...]

positional arguments:
  model

options:
  -h, --help       show this help message and exit
  --host HOST
  --budget BUDGET  VRAM budget in GB (default 14.5)
  --kv {f16,q8_0,q4_0}
                   the server's OLLAMA_KV_CACHE_TYPE (default: the registry's kv_cache, this machine's variable, else f16)
  --json
```

</details>

## bench

Guarded: decode/prefill tok/s per Ollama model vs a stored baseline (lw\_bench.py)

<details><summary>Usage and options</summary>

```text
usage: lw.py bench [-h] [--host HOST] [--ctx CTX] [--runs RUNS] [--predict PREDICT] [--tol TOL]
                   [--save] [--force] [--parallel 1,2,4] [--json]
                   model [model ...]

positional arguments:
  model

options:
  -h, --help         show this help message and exit
  --host HOST
  --ctx CTX
  --runs RUNS
  --predict PREDICT
  --tol TOL          slow when decode < (1 - tol) x baseline
  --save             store the medians as the baseline
  --force            run even when another model is loaded
  --parallel 1,2,4   instead: how many requests at once the host really serves (lw_sweep.py).
                     Refuses while any model is loaded; with --force a loaded MODEL keeps its
                     context, not --ctx, and its keep_alive
  --json
```

</details>
