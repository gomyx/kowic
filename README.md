# kowic

Process tree resource monitor: kowic runs a command and records the memory and CPU used by it and all of its children.

## Why the usual tools miss

The shell's `time` keyword and `/usr/bin/time` report the peak of a single process, not the sum of everything running at once. A build that launches sixteen compilers looks modest and then gets killed by the kernel for memory. Watching a process viewer by hand misses the peak entirely if it lasts two seconds.

## Usage

```sh
kowic -- make -j8
kowic --interval 50ms --csv usage.csv -- pytest
kowic --limit 4G -- ./train.py
```

The command's output passes through untouched and the summary is written to standard error at the end.

## Summary fields

| Field | Meaning |
|---|---|
| peak rss | highest combined resident memory |
| peak procs | most processes alive at once |
| cpu time | user plus system, all children |
| wall | elapsed time |
| heaviest | the largest single process |

## Measuring honestly

Adding resident sizes counts shared pages many times. On Linux kowic uses proportional set size, which divides shared pages among their users, and says so in the report. Where only resident size is available the figure is marked as an overestimate.

## Short lived children

Sampling can miss a process that starts and ends between two readings. CPU time is still correct because it is collected when each child is reaped, but memory peaks of very short processes may be absent. Lower the interval if that matters, at a small cost in overhead.

## Control groups

With `--cgroup`, on a system where you have permission, the command runs in its own group and the kernel's peak counter is read directly, which is exact. This is the preferred mode in containers.

## Limits

`--limit` terminates the whole tree when the combined figure crosses the threshold and reports which process was largest then. This is a gentler failure than letting the out of memory killer choose a victim on a shared runner.

## Exit status

The wrapped command's status is returned unchanged, except 137 when the limit was enforced. Signals are forwarded to the child group.

## Comparing runs

`--json` saves the summary, and `kowic compare a.json b.json` shows the change in each field, which is enough to notice a memory regression in continuous integration.

## Installing

It is a single script needing only Python. Nothing runs in the background afterwards.

## Plotting

The CSV has one row per sample with a timestamp, total memory, total CPU and process count, so any plotting tool can draw the shape of a run. A sawtooth usually means sequential jobs, and a steady climb suggests a leak.

## Reading the numbers

A process count far above the number of processor cores means the job is oversubscribed, and reducing parallelism often makes it faster while using less memory. CPU time divided by wall time gives the average number of cores kept busy, and the summary prints that ratio. A ratio near one on a parallel build suggests a serial bottleneck worth finding.

## Overhead

Sampling at the default interval costs well under one percent of a core. Very large trees take longer to enumerate, and the interval stretches automatically in that case.
