# Working on the cluster through the tmux tab

The cluster (WCSS LEM) is reached through an already-open ssh connection in tmux session `lem`,
window 0 (`lem:0`). It usually sits inside an `srun` allocation on a compute node.

## Rule: never open a new ssh connection

- Do **not** run `ssh`, `scp`, `rsync -e ssh` or anything else that connects to `ui.wcss.pl` or a
  compute node from the local machine, not even for a "quick read-only look".
- Everything on the cluster goes through `lem:0`: type commands with `tmux send-keys`, read the
  result with `tmux capture-pane`, or with `tmux pipe-pane` for long output.
- Files get to the cluster with git (commit + push locally, `git pull` in the tab), not with `scp`.
- The local machine cannot see the cluster's filesystem (`/lustre/...`). Read cluster files by
  printing them in the tab (`tail`, `grep`, `sed -n`) and capturing the pane.

## Send a command

```bash
tmux send-keys -t lem:0 "clear; <command>" Enter
```

- `clear` first, so the capture holds only this command's output.
- Quote carefully: inside the double quotes escape `$` as `\$` when it must be expanded on the
  cluster (`\$SLURM_JOB_ID`, `\$(hostname)`), leave it bare to expand locally.
- Control keys: `tmux send-keys -t lem:0 C-c` (interrupt), `C-a d` (detach from a `screen` session).
- Use `-l` to send text literally if it contains words tmux would read as key names.
- The tab is one shell. If a command is still running there, the next `send-keys` is typed into
  that command, not run. Check the prompt is back before sending the next one.

## Read the result

```bash
sleep 5; tmux capture-pane -p -t lem:0 | grep -v '^$' | tail -30
```

- `-p` prints to stdout. The visible screen only holds about one screenful.
- `-S -` adds the whole scrollback, but tmux keeps only `history-limit` lines (2000 by default),
  so older lines are gone. Do not rely on it for anything long (3000 lines of `cat` came back as 2000).
- Long lines wrap in the pane. Add `| cut -c1-160` on the cluster side (or locally) to keep the
  output readable.
- Wait for a command to finish by polling the pane for a marker you print yourself:
  `command; echo RC=\$?`, then look for `RC=` in the capture.

## Long output: write to a file on the cluster, then print only what you need

For anything longer than a screen (installs, training, job logs), do not read the pane. Send the
output to a log file in the tab and look at slices of it:

```bash
tmux send-keys -t lem:0 "clear; ./run_it.sh > ~/run.log 2>&1; echo RC=\$?" Enter     # or use tee
tmux send-keys -t lem:0 "clear; tail -n 20 ~/run.log | cut -c1-160" Enter
tmux send-keys -t lem:0 "clear; grep -n -E 'Error|Traceback|STEP' ~/run.log | tail" Enter
```

For Slurm jobs the `.out` / `.err` files do the same job:
`tail -n 20 logs/setup/<job>-<id>.out`, `sacct -j <id> -n -X -o State,Elapsed`, `squeue -u $USER`.

## `pipe-pane`: copy everything a pane prints to a local file

When you need the complete output of one command, including more than `history-limit` lines:

```bash
OUT=/tmp/pane_out.txt; rm -f $OUT
tmux pipe-pane -o -t lem:0 "cat > $OUT"            # start recording
tmux send-keys -t lem:0 "clear; cat big_file.txt" Enter
sleep 3
tmux pipe-pane -t lem:0                            # no command = stop recording
wc -l $OUT
```

- The file is raw terminal output: it contains escape codes, `\r`, the echoed command and the
  prompt. Strip with `tr -d '\r'`, or `sed 's/\x1b\[[0-9;?]*[a-zA-Z]//g'`.
- Always stop it again (`tmux pipe-pane -t lem:0`), or it keeps appending.
- Use a scratch path (not a file the repo tracks), and wait long enough that the command has finished.

## Waiting without blocking

- Poll with a short `sleep` (under about 100 s per tool call), then capture. Several short polls are better
  than one long one.
- A command that finishes in the tab while you were not looking is not lost: its output is in the pane
  and in any log file you wrote.

## Practical notes for this cluster

- `lem:0` may be a `screen` session or an `srun` shell. The interactive allocation has its own
  limits (the usual one was 1 h, 10 GB RAM): a big job there can be OOM-killed (`dmesg | tail` shows
  `oom-kill`). Use `sbatch` for heavy work (`lem-gpu-short`, account `hpc-kamildeja-1773916679`).
- Modules are not loaded in non-login shells: `source /usr/local/sbin/modules.sh` first.
- Keep big data off `$HOME` (nearly full); use `/lustre/pd03/hpc-kamildeja-1773916679/...`. See `wcss_tips.md`.
- Setup scripts for LEM live in `foundry-priv/scripts/setup/wcss_lem/` (`README.md` there).
