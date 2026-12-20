# Jobserver Projects and Runlater!

**User:** Anonymous  
**Created:** 2026/12/20 9:36:55  
**Updated:** 2026/12/20 11:06:55  
**Exported:** 2026/12/20 11:07:34  
**Link:** [https://chatgpt.com/c/6b2793a7-17e0-83eb-ab58-1291d33c755a](https://chatgpt.com/c/6b2793a7-17e0-83eb-ab58-1291d33c755a)  

## Prompt:
12/20/2026, 9:44:15 AM

do you know projects to run a machine-level "jobserver" (like the jobserver of GNU make), so the user can start many CPU-intensive jobs at once, and each job has a "jobclient" to request a "job token" from the jobserver, so the machine has a maximum load of 100% CPU time, so if each job needs all CPU cores then only one job runs at a time.

a related project of mine is [https://github.com/milahu/gnumake-tokenpool](https://github.com/milahu/gnumake-tokenpool) which is a python implementation of the GNU make jobserver and jobclient functions, which are rather trivial to implement, because its just multiple processes talking to each other via pipes

a related project idea of mine is the "project runlater" where the user can submit CPU-intensive jobs to a "todo queue" which is run every time the user goes to sleep (usually between hour 22 in the evening and hour 8 in the morning). do you know any such project that are already implemented?

## Response:
12/20/2026, 9:44:20 AM

> **⁨Searched⁩ ⁨⁨14⁩ websites⁩**
>
> 
>
> Worked for 8s

Yes! In fact, there are several projects implementing **exactly the idea of a machine-wide GNU Make jobserver**, including some interesting work by Gentoo developers. There are also some fairly mature implementations of your `runlater` idea, although I haven't found one that combines all your requirements into a single lightweight tool.

I'd distinguish between three related problems:

- **Global jobserver:** dynamically distribute CPU tokens between independently started processes.
- **Resource-aware job queue:** schedule jobs according to their declared resource requirements.
- **Time-aware job queue:** execute queued jobs only during certain hours or while the user is inactive.

## 1. Machine-wide GNU Make jobservers

### Guildmaster

**Repository:** [codeberg.org/amonakov/guildmaster](https://codeberg.org/amonakov/guildmaster?utm_source=chatgpt.com)  
**License:** ISC

Probably one of the closest matches to your first idea.

Guildmaster implements a system-wide GNU Make-compatible jobserver using CUSE (Character Device in Userspace). It exposes a FIFO-like character device at `/dev/guild`.

Clients are configured simply by setting:

```bash
export MAKEFLAGS="--jobserver-auth=fifo:/dev/guild"
```

On Gentoo, you can install and enable it with:

```bash
emerge --ask dev-build/guildmaster
systemctl enable --now guildmaster
```

This allows independently started build processes to share the same token pool, without requiring a common parent process. ([packages-cdn.gentoo.org](https://packages-cdn.gentoo.org/packages/dev-build/guildmaster?utm_source=chatgpt.com))

### Steve

**Author:** Michał Górny (Gentoo)

Another implementation specifically designed to solve the system-wide jobserver problem.

There are two particularly relevant articles by its author:

- [One jobserver to rule them all](https://blogs.gentoo.org/mgorny/2025/11/30/one-jobserver-to-rule-them-all/?utm_source=chatgpt.com) - November 2025
- [How hard is it to get a jobserver client right?](https://blogs.gentoo.org/mgorny/2026/09/02/how-hard-is-it-to-get-a-jobserver-client-right/?utm_source=chatgpt.com) - September 2026

I strongly recommend reading both, especially considering your `gnumake-tokenpool` project.

Steve goes beyond a simple named pipe implementation and addresses problems such as token accounting, lost tokens, debugging token ownership and misbehaving jobclients. It uses a userspace filesystem approach to emulate the jobserver interface while maintaining additional state. ([Planet Gentoo](https://blogs.gentoo.org/mgorny/2025/11/30/one-jobserver-to-rule-them-all/?utm_source=chatgpt.com))

### BuildBroker

**Repository:** [github.com/jmmv/buildbroker](https://github.com/jmmv/buildbroker/?utm_source=chatgpt.com)

**Article:** [Taming an explosion of parallel builds](https://jmmv.dev/2026/12/standalone-make-jobserver.html?utm_source=chatgpt.com)

Another standalone GNU Make jobserver implementation, motivated by the problem of multiple independent builds running simultaneously on the same machine.

The author also discusses the distinction between limiting the number of job tokens and limiting actual resource consumption. ([Julio Merino (jmmv.dev)](https://jmmv.dev/2026/12/standalone-make-jobserver.html?utm_source=chatgpt.com))

### Yocto / OpenEmbedded shared jobserver

There was also a Yocto patch series in April 2024 implementing a shared jobserver, including a Python service and systemd unit.

**Source:** [Yocto — Jobserver support patch series](https://patchwork.yoctoproject.org/project/oe-core/patch/20240403070204.367470-2-martin%40geanix.com/?utm_source=chatgpt.com)

It supports an external jobserver shared between multiple builds, configured through a `JOBSERVER_FIFO` variable. This is particularly interesting given your own Python implementation. I haven't verified whether the patch series was ultimately merged. ([Patchwork](https://patchwork.yoctoproject.org/project/oe-core/patch/20240403070204.367470-2-martin%40geanix.com/?utm_source=chatgpt.com))

## 2. Two fundamental problems with a machine-wide GNU Make jobserver

You are right that the basic protocol is rather trivial to implement. However, making it reliable as a long-running system service introduces some interesting problems.

### Lost tokens

Consider:

```python
token = os.read(jobserver_fd, 1)
do_expensive_work()
os.write(jobserver_fd, token)
```

Even with `try/finally`, the process can receive `SIGKILL`, encounter a segmentation fault or be killed by the OOM killer.

The token is then lost permanently.

For a conventional GNU Make jobserver, this is less problematic because the lifetime of the jobserver is usually limited to the lifetime of a build.

For a machine-wide jobserver running for months, eventually all tokens could disappear.

This is one motivation for the more sophisticated implementations mentioned above. ([Planet Gentoo](https://blogs.gentoo.org/mgorny/2025/11/30/one-jobserver-to-rule-them-all/?utm_source=chatgpt.com))

### The implicit token

GNU Make assumes that every invocation already owns one implicit job slot.

Consequently, if you have a global jobserver containing 16 tokens and independently start 10 GNU Make processes, you could end up with:

```text
16 explicit tokens
10 implicit tokens
------------------
26 concurrent jobs
```

The solution is to acquire a token *before* starting each top-level GNU Make process.

For example, using a hypothetical wrapper:

```bash
jobclient -- make
jobclient -- ninja
jobclient -- cargo build
```

Each wrapper accounts for the implicit token of its child. This is also a problem the Gentoo developers are addressing. ([Planet Gentoo](https://blogs.gentoo.org/mgorny/2025/11/30/one-jobserver-to-rule-them-all/?utm_source=chatgpt.com))

### A third problem: atomic acquisition of multiple tokens

This is especially relevant to your specific use case.

Suppose you have 16 CPU cores and two programs that each require 16 tokens.

If both programs acquire tokens one at a time, you could end up with:

```text
job A: owns 8 tokens, waiting for another 8
job B: owns 8 tokens, waiting for another 8

available tokens: 0

DEADLOCK
```

A plain pipe-based jobserver does not provide an atomic blocking operation to acquire exactly N tokens.

For this use case, I would consider a **weighted counting semaphore** with atomic multi-token acquisition, implemented through a Unix domain socket daemon.

## 3. Task Spooler - probably the simplest existing solution

**Documentation:** [tsp(1) — Debian manpage](https://manpages.debian.org/testing/task-spooler/tsp.1.en.html)

Task Spooler (`ts` or `tsp`) is a lightweight Unix batch scheduler that already supports specifying how many CPU slots each job requires.

For example, on a machine with 16 logical CPUs:

```bash
tsp -S 16

tsp -N 16 ./job1
tsp -N 16 ./job2
tsp -N 8  ./job3
tsp -N 8  ./job4
tsp -N 4  ./job5
```

The intended resource allocation is:

```text
time ──────────────────────────────────────>

job1  [======== 16 ========]
job2                       [======== 16 ========]
job3                                            [=== 8 ===]
job4                                            [=== 8 ===]
job5                                                       [4]
```

The `-S` option sets the total number of available slots, while `-N` specifies how many free slots a job requires before it can start. ([manpages.debian.org](https://manpages.debian.org/testing/task-spooler/tsp.1.en.html))

You can also run it in foreground mode, making it behave somewhat like a blocking jobclient:

```bash
tsp -f -N 16 ./expensive-command
```

Or define a shell function:

```bash
jobclient() {
    local slots=$1
    shift
    tsp -f -N "$slots" "$@"
}
```

Then:

```bash
jobclient 4 ./job1 &
jobclient 8 ./job2 &
jobclient 8 ./job3 &
wait
```

The main differences from your proposed architecture are that resource requirements are normally static, the scheduler is per-user by default, and it doesn't implement the GNU Make jobserver protocol.

Nevertheless, **Task Spooler already implements much of your desired scheduling behavior for arbitrary commands**, without requiring modifications to the commands themselves.

## 4. Your `runlater` idea: Pueue

**Repository:** [github.com/Nukesor/pueue](https://github.com/Nukesor/pueue?utm_source=chatgpt.com)  
**Language:** Rust

This is probably what I would use as the starting point for your second idea.

Pueue is a persistent command-line task queue with a background daemon. It supports concurrent execution, independent task groups, dependencies, delayed execution, persistent logs, queue restoration, and pausing and resuming running tasks. It also preserves the working directory and environment of submitted commands. ([GitHub](https://github.com/Nukesor/pueue?utm_source=chatgpt.com))

You could implement most of `runlater` with Pueue and two cron entries.

### Create a dedicated queue

```bash
pueue group add runlater

pueue parallel -g runlater 1

pueue pause -g runlater
```

### Create a shell function

```bash
runlater() {
    pueue add -g runlater -- "$@"
}
```

### Submit jobs throughout the day

```bash
runlater make -j16
runlater cargo build --release
runlater ./encode-videos.sh
runlater ./compress-backups.sh
runlater ./update-search-index.sh
```

### Automatically start and stop the queue

```cron
# Start processing jobs at 22:00
0 22 * * * /usr/bin/pueue start -g runlater

# Pause processing jobs at 08:00
0 8 * * * /usr/bin/pueue pause -g runlater
```

Pueue supports pausing an entire group, including running tasks, and preventing additional tasks from starting. ([GitHub](https://github.com/chenxluo/pueue-skill/blob/main/pueue.wiki/Groups.md?utm_source=chatgpt.com))

The resulting behavior would be approximately:

```text
          08:00                     22:00
            │                         │
Monday      │      collect jobs       │ execute jobs
Tuesday     │      collect jobs       │ execute jobs
Wednesday   │      collect jobs       │ execute jobs
Thursday    │      collect jobs       │ execute jobs
```

A job taking 30 hours could theoretically be spread across three nights, assuming the machine stays running and the process tolerates suspension.

I haven't executed these commands locally. You would also need to ensure that cron can access the correct user's Pueue daemon and that the executable path is correct. For a more robust implementation, I would use systemd user timers and reconcile the queue state at startup.

## 5. Other related projects

These are also worth investigating, although they're less exact matches.

| Project | Main concept | Relevance |
|---|---|---|
| GNU Parallel `sem` | Named counting semaphore | Independent shell commands sharing a concurrency limit |
| Task Spooler | Weighted job queue | Static CPU token requirements |
| Pueue | Persistent task queue | Your `runlater` idea |
| GNU `batch` / `atd` | Load-dependent scheduling | Run jobs when system load is low |
| `anacron` | Deferred periodic execution | Jobs on machines that aren't always running |
| `systemd.timer` | Calendar-based scheduling | Implement overnight execution windows |
| `systemd` slices | Hierarchical resource control | Enforce actual CPU and memory limits |
| `flock` | Exclusive file locking | Trivial single-token jobserver |
| Slurm | Resource-aware batch scheduler | More complete but considerably heavier solution |
| HTCondor | Opportunistic computing | Use idle workstation resources |

In particular, **opportunistic computing** and **cycle scavenging** are useful search terms for the broader concept behind your `runlater` idea.

HTCondor is conceptually interesting because it was designed, among other things, to exploit workstation resources while their owners aren't using them. However, it is probably overengineered for a personal computer.

## 6. How I would design a combined `jobserver` and `runlater`

I think there is still room for a lightweight Unix-oriented project combining these ideas.

Something with an interface like:

```bash
# Start a system-wide jobserver
jobserver --cpus=16 --memory=32G

# Run immediately when resources are available
jobclient --cpus=4 -- command1
jobclient --cpus=8 -- command2
jobclient --cpus=all -- command3

# Queue for overnight execution
runlater --cpus=all -- command4
runlater --cpus=4 --memory=8G -- command5

# Inspect the queue
runlater list

# Manually switch between day and night mode
runlater start
runlater pause
```

With an architecture like:

```text
                  jobserver daemon
                ┌─────────────────────┐
                │ CPU token pool      │
                │ memory token pool   │
                │ scheduling policy   │
                │ persistent queue    │
                └──────────┬──────────┘
                           │
             ┌─────────────┴─────────────┐
             │                           │
      GNU Make FIFO               Unix domain socket
             │                           │
      ┌──────┼──────┐             ┌──────┴──────┐
      │      │      │             │             │
     make  ninja  cargo       jobclient     runlater
```

I would support two protocols: GNU Make compatibility for existing build tools, and a native socket-based protocol for richer resource requests.

The native protocol could be as simple as:

```json
{
  "action": "acquire",
  "cpus": 8,
  "memory": 8589934592,
  "priority": 0
}
```

The server would block the request until all requested resources were simultaneously available.

A benefit of Unix domain sockets is that the daemon can associate allocations with a connection and reclaim them when the connection closes unexpectedly, provided connection lifetime correctly tracks the work being performed.

### Configuration

For example:

```toml
[resources]
cpus = "auto"
memory = "80%"

[queues.default]
enabled = true
priority = 100

[queues.runlater]
enabled = "22:00-08:00"
priority = 10
outside_window = "suspend"

[queues.idle]
idle_seconds = 600
priority = 5
outside_window = "suspend"
```

I would also consider using Linux cgroups v2 for resource enforcement and process-tree suspension:

| Interface | Purpose |
|---|---|
| `cpu.max` | Hard CPU bandwidth limit |
| `cpu.weight` | Relative CPU scheduling priority |
| `memory.max` | Hard memory limit |
| `memory.high` | Memory pressure threshold |
| `io.weight` | Relative I/O priority |
| `cgroup.freeze` | Suspend and resume entire process trees |
| `cgroup.events` | Detect when a process tree becomes empty |

The important distinction is that **tokens control admission, whereas cgroups control actual resource consumption**. Combining both would allow the scheduler to prevent oversubscription even when a program incorrectly declares its CPU requirements, assuming appropriate per-job limits are configured.

One caveat for `runlater`: suspending a process doesn't release its memory, file locks or other resources. For some workloads, a policy of letting running jobs finish but not starting new ones after 08:00 would be preferable.

## 7. Is there still a reason to implement your own project?

I would summarize the existing implementations like this:

| Feature | Guildmaster / Steve | Task Spooler | Pueue | Proposed combined project |
|---|:---:|:---:|:---:|:---:|
| GNU Make jobserver protocol | ✓ | - | - | ✓ |
| Machine-wide token pool | ✓ | Per-user default | Per-user default | ✓ |
| Arbitrary shell commands | Via wrapper | ✓ | ✓ | ✓ |
| Dynamic token acquisition | ✓ | - | - | ✓ |
| Static weighted CPU requests | Not native to protocol | ✓ | - | ✓ |
| Persistent task queue | - | Limited | ✓ | ✓ |
| Pause/resume queue | - | Limited | ✓ | ✓ |
| Recurring overnight window | - | External | External | ✓ |
| Memory-aware scheduling | - | - | - | ✓ |
| Enforced resource limits | - | - | - | ✓ |

This is a documentation-based comparison, not a runtime test of every implementation.

**For your existing `gnumake-tokenpool` project, I would investigate Steve and Guildmaster first.** They are remarkably close to your proposed machine-level jobserver and have already encountered some of the less obvious protocol problems.

**For `runlater`, I would investigate Pueue and Task Spooler first.** Pueue plus systemd timers could already provide most of the desired functionality.

What I haven't found is a small, general-purpose, single-machine scheduler that combines GNU Make-compatible dynamic token allocation, atomic weighted resource requests, persistent deferred execution, automatic day/night scheduling and cgroup-based enforcement. That combination could be a worthwhile project in its own right.

---

**Sources:**

- [dev-build/guildmaster – Gentoo Packages](https://packages-cdn.gentoo.org/packages/dev-build/guildmaster?utm_source=chatgpt.com)
- [One jobserver to rule them all – Michał Górny](https://blogs.gentoo.org/mgorny/2025/11/30/one-jobserver-to-rule-them-all/?utm_source=chatgpt.com)
- [Taming an explosion of parallel builds - Julio Merino (jmmv.dev)](https://jmmv.dev/2026/12/standalone-make-jobserver.html?utm_source=chatgpt.com)
- [[1/5] classes: jobserver: support gnu make fifo jobserver - Patchwork](https://patchwork.yoctoproject.org/project/oe-core/patch/20240403070204.367470-2-martin%40geanix.com/?utm_source=chatgpt.com)
- [tsp(1) — task-spooler — Debian testing — Debian Manpages](https://manpages.debian.org/testing/task-spooler/tsp.1.en.html)
- [GitHub - Nukesor/pueue: :stars: Manage your shell commands. · GitHub](https://github.com/Nukesor/pueue?utm_source=chatgpt.com)

## Prompt:
12/20/2026, 10:01:02 AM

# Response annotations:
Each item contains text selected from an earlier Codex response and may include a user comment. Treat items as Annotation 1, Annotation 2, and so on in array order. Use every selection as context and address every comment. For every annotation you address, include `:codex-annotation{index="N" id="ID"}`, where N is its one-based array position and ID is its exact id (omit the id attribute if absent). Do not use unstructured annotation labels.
<response-annotations>
[{"id":"032aa489-af1c-42f4-bc98-735d372e0d8c","text":"there are several projects implementing exactly the idea of a machine-wide GNU Make jobserver, including some interesting work by Gentoo developers","source":{"contentOffsets":{"startOffset":14,"endOffset":161},"bodyOffsets":{"startOffset":14,"endOffset":161},"messageId":"bdbc6c91-90a9-466b-bd03-ba4863e349a0","startOffset":14,"endOffset":161}}]
</response-annotations>

## My request:
> there are several projects implementing exactly the idea of a machine-wide GNU Make jobserver, including some interesting work by Gentoo developers

gentoo linux, yes... i am running nixos linux, do you know any established/stable/mainstream solutions which are already implemented in nixos linux, probably as nixos modules?

## Response:
12/20/2026, 10:01:06 AM

> **⁨Searched⁩ ⁨⁨3⁩ websites⁩**
>
> 
>
> Worked for 8s

:codex-annotation{index="1" id="032aa489-af1c-42f4-bc98-735d372e0d8c"}

I looked specifically for existing NixOS modules and nixpkgs integrations. **I couldn't find an established NixOS module implementing a machine-wide GNU Make-compatible jobserver** like Guildmaster or Steve.

However, there are several established solutions already integrated into the NixOS ecosystem that address different parts of your problem.

## 1. Overview of existing NixOS solutions

| Solution | NixOS integration | CPU token allocation | Persistent queue | Arbitrary commands |
|---|---|---|---|---|
| Slurm | `services.slurm` | Yes, static | Yes | Yes |
| Pueue | `services.pueue` (Home Manager) | Job count | Yes | Yes |
| GNU at / batch | `services.atd` | Load-based | Yes | Yes |
| systemd slices | `systemd.slices` | Resource limits | No | Yes |
| Nix daemon | `nix.settings` | Static configuration | No durable queue | No |
| GNU Parallel | `pkgs.parallel` | Semaphores | No | Yes |
| Task Spooler | Package-level solution | Weighted slots | Limited | Yes |
| Guildmaster | No module found | Dynamic | No | Compatible clients |
| Steve | No module found | Dynamic | No | Compatible clients |

The most interesting ones for your use case are **Slurm, Pueue and systemd slices**.

## 2. Slurm - an actual machine-wide resource scheduler

- [NixOS module options: services.slurm](https://mynixos.com/nixpkgs/options/services.slurm)
- [Upstream documentation: CPU management](https://slurm.schedmd.com/cpu_management.html?utm_source=chatgpt.com)

Slurm is probably the most established, production-proven implementation of your idea that already has an official NixOS module.

Although primarily developed for HPC clusters and supercomputers, nothing prevents you from running a single-node cluster on your personal computer.

The NixOS module already exposes configuration options for the controller, compute nodes, partitions, process tracking, cgroups and additional scheduler configuration. ([MyNixOS](https://mynixos.com/nixpkgs/options/services.slurm))

A configuration would start approximately like this:

```nix
{ config, ... }:

let
  hostname = config.networking.hostName;
in
{
  services.slurm = {
    server.enable = true;
    client.enable = true;

    clusterName = "localhost";
    controlMachine = hostname;

    nodeName = [
      "${hostname} CPUs=16 State=UNKNOWN"
    ];

    partitionName = [
      "local Nodes=${hostname} Default=YES State=UP"
    ];

    extraConfig = ''
      SelectType=select/cons_tres
      SelectTypeParameters=CR_CPU
    '';
  };
}
```

This is an illustrative configuration, not a tested, complete NixOS module. Authentication, hardware topology and cgroup configuration may require additional settings.

Once configured, you could do:

```bash
srun -n1 -c16 ./job1 &
srun -n1 -c16 ./job2 &
srun -n1 -c8  ./job3 &
srun -n1 -c8  ./job4 &
wait
```

Or explicitly request exclusive access to the machine:

```bash
srun --exclusive ./expensive-job
```

By default, `srun` blocks until the requested resources become available. ([slurm.schedmd.com](https://slurm.schedmd.com/srun.html?utm_source=chatgpt.com))

Alternatively, submit asynchronous jobs:

```bash
sbatch --cpus-per-task=16 --wrap="./job1"
sbatch --cpus-per-task=8  --wrap="./job2"

squeue
```

This gives you something conceptually very similar to:

```bash
jobclient --tokens=16 ./job1
jobclient --tokens=8 ./job2
```

The disadvantage is that Slurm is relatively complex infrastructure for a single-user workstation. Also, it doesn't implement the GNU Make token protocol.

## 3. Pueue - already implemented as a Home Manager module

- [Home Manager option: services.pueue.enable](https://mynixos.com/home-manager/option/services.pueue.enable)

For your `runlater` project, this is particularly interesting.

```nix
# home.nix
{
  services.pueue.enable = true;
}
```

This enables the Pueue command-line process scheduler and manager through Home Manager. ([MyNixOS](https://mynixos.com/home-manager/option/services.pueue.enable))

You could combine it with declarative systemd user timers.

For example, assuming you have already created a group called `runlater`:

```nix
{ pkgs, ... }:

let
  pueue = "${pkgs.pueue}/bin/pueue";
in
{
  services.pueue.enable = true;

  home.shellAliases = {
    runlater = "pueue add -g runlater --";
  };

  systemd.user.services.runlater-start = {
    Unit.Description = "Start overnight jobs";

    Service = {
      Type = "oneshot";
      ExecStart = "${pueue} start -g runlater";
    };
  };

  systemd.user.services.runlater-pause = {
    Unit.Description = "Pause overnight jobs";

    Service = {
      Type = "oneshot";
      ExecStart = "${pueue} pause -g runlater";
    };
  };

  systemd.user.timers.runlater-start = {
    Timer.OnCalendar = "*-*-* 22:00:00";
    Install.WantedBy = [ "timers.target" ];
  };

  systemd.user.timers.runlater-pause = {
    Timer.OnCalendar = "*-*-* 08:00:00";
    Install.WantedBy = [ "timers.target" ];
  };
}
```

Initial setup:

```bash
pueue group add runlater
pueue parallel -g runlater 1
pueue pause -g runlater
```

Then:

```bash
runlater nix build .#some-package
runlater make -j16
runlater ffmpeg ...
runlater ./compress-backups.sh

pueue status
```

This is probably the closest lightweight solution to your `runlater` idea.

The example is untested and would need startup state reconciliation to correctly handle reboots, missed timers and user logouts. You may also want systemd user lingering.

## 4. systemd slices - already built into NixOS

This is arguably the most mainstream solution for controlling aggregate resource consumption.

You don't need to install additional software.

```nix
{
  systemd.slices.backgroundjobs = {
    description = "CPU-intensive background jobs";

    sliceConfig = {
      CPUAccounting = true;
      MemoryAccounting = true;
      IOAccounting = true;

      CPUWeight = 10;
      IOWeight = 10;

      MemoryHigh = "70%";
      MemoryMax = "85%";
    };
  };
}
```

Then you could run commands in that slice using a suitably authorized system-level `systemd-run`:

```bash
sudo systemd-run \
  --scope \
  --slice=backgroundjobs.slice \
  ./expensive-command
```

Or assign existing NixOS services to it:

```nix
{
  systemd.services.nix-daemon.serviceConfig = {
    Slice = "backgroundjobs.slice";
  };
}
```

You can also configure a hard CPU bandwidth limit:

```nix
CPUQuota = "1600%";
```

Note that systemd interprets `100%` as **one logical CPU**, not the entire machine.

| CPUQuota | Equivalent CPU capacity |
|---|---:|
| `100%` | 1 core |
| `400%` | 4 cores |
| `800%` | 8 cores |
| `1600%` | 16 cores |

However, this does **not** solve your original scheduling problem.

If two jobs each spawn 16 CPU-intensive threads on a 16-core machine, both will still execute concurrently, competing for CPU time.

A jobserver would instead prevent the second job from starting until sufficient tokens become available.

That distinction matters for memory usage, CPU cache locality, context switching and disk I/O.

## 5. Nix itself has a related problem

Interestingly, NixOS's default build parallelism configuration is itself a good example of why a global jobserver would be useful.

The relevant options are:

```nix
{
  nix.settings = {
    max-jobs = "auto";
    cores = 0;
  };
}
```

These are the documented NixOS defaults. `max-jobs` controls parallel derivation builds, while `cores` controls the suggested parallelism inside each derivation. ([MyNixOS](https://mynixos.com/nixpkgs/option/nix.settings.cores?utm_source=chatgpt.com))

On a 16-core machine, this potentially results in:

```text
16 parallel derivations
×
16 parallel compilation jobs per derivation
=
256 concurrent compilation jobs
```

The Nix reference manual explicitly acknowledges this oversubscription problem. ([nix.dev](https://nix.dev/manual/nix/2.34/advanced-topics/cores-vs-jobs.html?utm_source=chatgpt.com))

You can work around it with:

```nix
{
  nix.settings = {
    max-jobs = 1;
    cores = 0;
  };
}
```

Or:

```nix
{
  nix.settings = {
    max-jobs = 4;
    cores = 4;
  };
}
```

But both approaches are fundamentally static.

Consider the following comparison on a 16-core machine:

| Workload | `1 × 16` | `4 × 4` | Dynamic jobserver |
|---|---:|---:|---:|
| 16 single-threaded builds | 1 CPU | 4 CPUs | 16 CPUs |
| 1 highly parallel build | 16 CPUs | 4 CPUs | 16 CPUs |
| 2 highly parallel builds | 16 CPUs | 8 CPUs | 16 CPUs |
| 4 highly parallel builds | 16 CPUs | 16 CPUs | 16 CPUs |

These are idealized utilization figures, assuming cooperative builders and independent derivations.

Furthermore, Nix's build settings aren't a machine-wide semaphore coordinating arbitrary processes or guaranteeing a global limit across independent Nix invocations.

See also: [Nix Reference Manual — Tuning Cores and Jobs](https://nix.dev/manual/nix/2.34/advanced-topics/cores-vs-jobs.html?utm_source=chatgpt.com).

## 6. What about implementing `services.jobserver` in nixpkgs?

Considering your `gnumake-tokenpool` project, I think this is an interesting missing piece in the NixOS ecosystem.

Ideally, something like this would already exist:

```nix
{
  services.jobserver = {
    enable = true;

    tokens = "auto";

    fifo = "/run/jobserver/fifo";

    enableMakeFlags = true;

    enableNixIntegration = true;
  };
}
```

This is a proposed interface, not an existing NixOS module.

The particularly interesting part would be integrating it with Nix's sandboxed builds.

A starting point for exposing an external FIFO to build sandboxes would be:

```nix
{
  nix.settings.extra-sandbox-paths = [
    "/run/jobserver"
  ];

  environment.variables.MAKEFLAGS =
    "--jobserver-auth=fifo:/run/jobserver/fifo";
}
```

However, this alone would **not** be sufficient. Nix builds use sanitized environments, nixpkgs build hooks can explicitly supply `-j` arguments, top-level implicit tokens need accounting, and exposing a shared jobserver to untrusted builds introduces security and denial-of-service concerns.

A robust implementation would ideally involve integration with `stdenv` and possibly the Nix daemon itself.

## 7. What I would choose on NixOS

Depending on how closely you want to reproduce the GNU Make jobserver semantics:

| Requirement | My choice |
|---|---|
| Established machine-wide resource scheduler | Slurm |
| Lightweight per-user weighted job queue | Task Spooler |
| Persistent overnight job queue | Pueue + systemd timers |
| Prevent background jobs slowing down desktop | systemd slices |
| Dynamic CPU sharing between independent builds | Guildmaster or Steve, packaged for NixOS |
| Dynamic CPU sharing between Nix derivations | New integration required |

**I would not consider Slurm a direct replacement for a GNU Make jobserver.** It solves resource allocation at the job level, whereas GNU Make's jobserver solves resource allocation at the individual worker level, dynamically throughout the lifetime of a job.

For that particular functionality, I have not found a mainstream, ready-to-enable NixOS module. I also haven't verified every current nixpkgs revision or third-party flake, so this is not proof that no implementation exists.

But there appears to be a genuine opportunity for a lightweight `services.jobserver` NixOS module, particularly one that addresses Nix's own `max-jobs × cores` oversubscription problem.

---

**Sources:**

- [services.slurm - MyNixOS](https://mynixos.com/nixpkgs/options/services.slurm)
- [Slurm Workload Manager - srun](https://slurm.schedmd.com/srun.html?utm_source=chatgpt.com)
- [Tuning Cores and Jobs - Nix 2.34.9 Reference Manual](https://nix.dev/manual/nix/2.34/advanced-topics/cores-vs-jobs.html?utm_source=chatgpt.com)

## Prompt:
12/20/2026, 10:09:07 AM

ok, so much for the server side of this "CPU scheduling problem". what about the client side? how can i make my CPU-intensive python scripts "well behaved" when there is some machine-level jobserver running (slurm, pueue, guildmaster, steve, ...)

the python script should be able to request a range of CPU slots, for example "i need at least one CPU core but ideally all CPU cores", and as soon as it receives N CPU slots, it should start working, limiting its load to N CPU cores

## Response:
12/20/2026, 10:09:10 AM

> **⁨Searched⁩ ⁨⁨9⁩ websites⁩**
>
> 
>
> Worked for 12s

What you're describing is known in the scheduling literature as **moldable job scheduling**, as opposed to rigid or malleable job scheduling.

| Scheduling model | Behaviour |
|---|---|
| Rigid | I need exactly 8 CPUs. Wait until available. |
| Moldable | I need 1-16 CPUs. Allocate whatever is available when I start. |
| Malleable | I need 1-16 CPUs. Dynamically adjust my parallelism while running. |

Your example is moldable, although I would also consider supporting malleable scheduling in the longer term.

From the Python application's perspective, I would want an API as simple as:

```python
from jobclient import acquire_cpus
from multiprocessing import Pool

with acquire_cpus(min=1, max=None) as num_cpus:
    print(f"allocated {num_cpus} CPUs")

    with Pool(num_cpus) as pool:
        results = pool.map(expensive_function, inputs)
```

Where `max=None` means as many CPUs as possible.

**The application should not need to know which jobserver implementation is running.**

Unfortunately, there isn't a universal protocol shared by Slurm, Pueue, GNU Make, Guildmaster and Steve. But you could implement a relatively small abstraction layer over them.

## 1. How the different jobservers communicate with clients

| Backend | Discovery mechanism | Allocation mechanism | Native range requests |
|---|---|---|---|
| GNU Make | `MAKEFLAGS` | Read/write tokens | Emulatable |
| Guildmaster | `MAKEFLAGS`, device | Read/write tokens | Emulatable |
| Steve | GNU Make-compatible interface | Read/write tokens | Emulatable |
| Slurm | `SLURM_*` environment | Scheduler allocation | Not directly via `--cpus-per-task` |
| Pueue | Queue configuration | Concurrent job count | No |
| Linux CPU affinity | `sched_getaffinity()` | Kernel CPU mask | No negotiation |
| Linux cgroups v2 | `cpu.max`, `cpuset.cpus.effective` | Kernel resource limits | No negotiation |
| No jobserver | None | Local fallback policy | N/A |

There is an important architectural distinction here:

**Some jobservers expect the application to request resources, while others expect the application to discover resources that have already been allocated to it.**

Your Python library should ideally support both.

## 2. GNU Make-compatible jobservers

For your specific range request of `min=1, max=all`, the GNU Make protocol is actually a very good fit.

You don't need a new protocol for this particular case.

The algorithm is:

1. Acquire one token using a blocking read, unless the parent has already provided an implicit slot.
2. Acquire additional tokens using non-blocking reads.
3. Stop when no more tokens are immediately available or the maximum is reached.
4. Start working with N workers.
5. Return all explicitly acquired tokens when finished.

For example, on a machine with 16 tokens:

```text
                      available
                          16
job A requests 1-16
job A receives 16          0

job B requests 1-16
job B blocks               0

job A finishes
job A releases 16         16

job B receives 16          0
```

Or with different maximums:

```text
                      available
                          16
job A requests 1-12
job A receives 12          4

job B requests 1-16
job B receives 4           0

job C requests 1-8
job C blocks               0

job A finishes
job A releases 12         12

job C receives 8           4
```

This is a greedy allocation policy. It doesn't guarantee fairness, but it matches your stated requirements quite closely.

### A particularly interesting property of POSIX pipes

For an ordinary POSIX pipe or FIFO, a blocking read does **not** wait until the entire requested number of bytes becomes available.

```python
tokens = os.read(fd, 16)
```

If the pipe contains only 5 bytes, this can immediately return 5 bytes.

If the pipe is empty and a writer remains connected, it blocks until data becomes available.

Consequently, for a conventional pipe-based jobserver, your entire range request could potentially be implemented as:

```python
tokens = os.read(fd, max_cpus)
num_cpus = len(tokens)
```

This naturally implements `min=1, max=max_cpus`, subject to normal short-read semantics.

That is a particularly elegant solution for your use case.

However, I would not assume that every GNU Make-compatible virtual device, including Guildmaster or Steve, implements multi-byte reads with exactly the same semantics as ordinary Linux pipes. That needs verification against each implementation.

## 3. Extending your `gnumake-tokenpool` project

I looked at the Python README of your project. Your existing public API is already quite close to what is needed:

```python
import gnumake_tokenpool

jobClient = gnumake_tokenpool.JobClient()

token = jobClient.acquire()

# do some work

jobClient.release(token)
```

([GitHub](https://raw.githubusercontent.com/milahu/gnumake-tokenpool/main/py/readme.md))

I would consider extending it with the following API:

```python
client.acquire()
client.try_acquire()

client.acquire_many(min_tokens=1, max_tokens=16)
client.release_many(tokens)

client.acquire_cpus(min_cpus=1, max_cpus=None)
```

Supporting context managers would be especially useful.

For example, here is a standalone implementation of the range acquisition algorithm for an **ordinary Linux pipe or FIFO**, independent of your existing library internals:

```python
import os
from contextlib import contextmanager

@contextmanager
def acquire_cpus(
    read_fd,
    write_fd,
    *,
    max_cpus=None,
):
    if max_cpus is None:
        max_cpus = len(os.sched_getaffinity(0))

    if max_cpus < 1:
        raise ValueError("max_cpus must be positive")

    tokens = os.read(read_fd, max_cpus)

    if not tokens:
        raise RuntimeError("jobserver disconnected")

    try:
        yield len(tokens)
    finally:
        remaining = memoryview(tokens)

        while remaining:
            written = os.write(write_fd, remaining)
            remaining = remaining[written:]
```

Usage:

```python
with acquire_cpus(read_fd, write_fd) as n:
    print(f"acquired {n} CPU slots")

    with multiprocessing.Pool(n) as pool:
        results = pool.map(work, inputs)
```

This assumes blocking file descriptors and no implicit token. It is an illustrative, untested implementation, not a complete GNU Make protocol client.

### Handling the GNU Make implicit token

I would make this an explicit property of the client:

```python
client = JobClient(implicit_token=True)
```

versus:

```python
client = JobClient(implicit_token=False)
```

Because these are fundamentally different situations:

```text
make -j16
└── python script.py
    └── already owns one implicit slot
```

```text
interactive shell
└── python script.py
    └── must acquire its first slot
```

In the first case, the client must not block waiting for its first explicit token. It can already perform useful work.

In the second case, assuming a machine-wide scheduler with no preallocated slot, it must wait.

I would also avoid setting `O_NONBLOCK` on an inherited GNU Make pipe descriptor, because that can change the file status flags for other processes sharing the same open file description.

### What about `min_cpus > 1`?

This is where the ordinary GNU Make protocol becomes insufficient for a straightforward implementation.

```python
with acquire_cpus(min_cpus=4, max_cpus=16) as n:
    ...
```

You cannot safely implement this by repeatedly performing blocking reads while retaining partially acquired tokens.

Two clients could each hold three tokens while waiting for a fourth.

For arbitrary minimums, you need an additional coordination mechanism, such as a central allocation daemon with atomic range requests, or a carefully designed reservation protocol.

For `min_cpus=1`, that complication disappears.

## 4. Slurm integration

Slurm normally allocates resources before your Python application starts.

For example:

```bash
srun --ntasks=1 --cpus-per-task=8 python script.py
```

Your Python application can discover this allocation through:

```python
import os

num_cpus = int(os.environ["SLURM_CPUS_PER_TASK"])
```

Slurm documents `SLURM_CPUS_PER_TASK` as the number of CPUs requested per task, when explicitly configured. ([slurm.schedmd.com](https://slurm.schedmd.com/srun.html?utm_source=chatgpt.com))

I would additionally respect the CPU affinity mask:

```python
def slurm_cpu_count():
    affinity = len(os.sched_getaffinity(0))

    allocated = int(
        os.environ.get("SLURM_CPUS_PER_TASK", "1")
    )

    return min(allocated, affinity)
```

The conservative fallback of one CPU is intentional.

However, Slurm's ordinary `--cpus-per-task` interface requests a fixed number of CPUs. It is not equivalent to:

```bash
# hypothetical syntax
srun --cpus-per-task=1-16 python script.py
```

For automatic moldable scheduling, you would need additional scheduler-side logic or a separate token allocator operating within a Slurm allocation.

I would not implement this by querying idle CPUs with `sinfo` and subsequently requesting that number, because that introduces a race between discovery and allocation.

## 5. Pueue integration

Pueue is not really a CPU jobserver. It is a command queue with configurable concurrency.

The simplest solution is to establish a convention using an environment variable.

For example:

```bash
pueue add -- env JOBCLIENT_CPUS=8 python script.py
```

Then:

```python
num_cpus = int(os.environ["JOBCLIENT_CPUS"])
```

Or, for a queue configured to execute only one job at a time:

```bash
pueue add -- env JOBCLIENT_CPUS="$(nproc)" python script.py
```

This doesn't provide dynamic negotiation or machine-wide accounting.

However, nothing prevents you from combining Pueue with a GNU Make-compatible jobserver:

```text
Pueue
  │
  ├── python job A ──┐
  ├── python job B ──┼── machine-wide jobserver
  └── python job C ──┘
```

Pueue decides **when** a job is allowed to start.

The jobserver decides **how much parallelism** that job is allowed to use.

For your `runlater` idea, I actually prefer this separation of responsibilities.

## 6. Existing Python libraries for CPU discovery

There are already some useful Python projects addressing part of this problem.

| Library | Purpose |
|---|---|
| `os.process_cpu_count()` | Available logical CPUs for the current process, Python 3.13+ |
| `os.sched_getaffinity()` | Linux CPU affinity mask |
| `joblib.cpu_count()` | CPU discovery with affinity and cgroup awareness |
| `loky` | Process pools and CPU resource discovery |
| `threadpoolctl` | Control native BLAS and OpenMP thread pools |
| `psutil` | Process affinity and system resource information |
| `gnumake-tokenpool` | Cooperative GNU Make token allocation |

I would particularly look at [joblib.cpu_count](https://joblib.readthedocs.io/en/latest/generated/joblib.cpu_count.html?utm_source=chatgpt.com) and [loky](https://github.com/joblib/loky?utm_source=chatgpt.com).

For example:

```python
from joblib import cpu_count

num_cpus = cpu_count()
```

This is a better fallback than:

```python
num_cpus = os.cpu_count()
```

because `os.cpu_count()` describes the machine rather than necessarily describing the resources available to the process.

But none of these CPU discovery functions reserves CPU slots. Two independently started processes may discover exactly the same available resources.

**Resource discovery is not resource allocation.**

## 7. Actually limiting Python to N CPUs

Acquiring N CPU tokens is only half of the problem.

The other half is ensuring your application doesn't accidentally introduce nested parallelism.

### Pure Python multiprocessing

```python
from concurrent.futures import ProcessPoolExecutor

with acquire_cpus() as n:
    with ProcessPoolExecutor(max_workers=n) as executor:
        results = list(executor.map(work, inputs))
```

This is usually sufficient if each worker is single-threaded and the main process only coordinates work.

### NumPy, SciPy, OpenBLAS, MKL, OpenMP

Consider:

```python
with multiprocessing.Pool(8) as pool:
    pool.map(numpy_function, inputs)
```

Each of those eight processes could independently start eight or more native computation threads.

```text
8 Python workers
×
8 OpenBLAS threads
=
64 computation threads
```

This is a common source of accidental oversubscription.

You can control much of this by setting environment variables **before importing the numerical libraries**:

```python
import os

for name in (
    "OMP_NUM_THREADS",
    "OPENBLAS_NUM_THREADS",
    "MKL_NUM_THREADS",
    "BLIS_NUM_THREADS",
    "NUMEXPR_NUM_THREADS",
):
    os.environ[name] = "1"
```

Alternatively, use [threadpoolctl](https://github.com/joblib/threadpoolctl?utm_source=chatgpt.com):

```python
from threadpoolctl import threadpool_limits

def work(item):
    with threadpool_limits(limits=1):
        return expensive_numpy_function(item)
```

Or, if your computation consists primarily of a single multithreaded numerical operation:

```python
with acquire_cpus() as n:
    with threadpool_limits(limits=n):
        result = expensive_numpy_function(data)
```

The important invariant is:

```text
number_of_processes × threads_per_process <= allocated_cpus
```

This is a useful approximation for CPU-bound workers, not an absolute kernel-enforced guarantee.

### Hard enforcement

If you want a strict aggregate CPU-time limit, Linux cgroups remain the appropriate solution.

For example, an allocation of four CPU slots corresponds to:

```text
cpu.max = 400000 100000
```

This limits the cgroup to four CPUs' worth of aggregate CPU time per quota period.

I would avoid having independent clients simply select the first N CPUs using `sched_setaffinity()`. Otherwise, two jobs allocated eight slots each might both select CPUs 0-7 while CPUs 8-15 remain idle.

CPU affinity is particularly useful when the scheduler allocates actual CPU identities rather than merely CPU counts.

## 8. A universal Python `jobclient` library

I think the most useful implementation would be a small Python library with interchangeable backends.

Something like:

```text
jobclient/
├── __init__.py
├── allocation.py
├── discovery.py
├── executor.py
└── backends/
    ├── gnumake.py
    ├── slurm.py
    ├── environment.py
    ├── cgroup.py
    ├── affinity.py
    └── local.py
```

With an API like:

```python
import jobclient

with jobclient.acquire(min_cpus=1) as allocation:

    print(allocation.cpus)
    print(allocation.backend)
    print(allocation.cpu_ids)
    print(allocation.exclusive)
```

And a higher-level API:

```python
import jobclient

with jobclient.ProcessPoolExecutor() as executor:
    results = list(executor.map(work, inputs))
```

Ideally, converting an existing Python script would be as simple as:

```diff
-from concurrent.futures import ProcessPoolExecutor
+from jobclient import ProcessPoolExecutor
```

### Automatic backend detection

I would use the following discovery policy:

```python
def detect_backend():
    if "JOBCLIENT_BACKEND" in os.environ:
        return explicit_backend()

    if "SLURM_JOB_ID" in os.environ:
        return SlurmBackend()

    if "JOBCLIENT_CPUS" in os.environ:
        return EnvironmentBackend()

    if "--jobserver-auth=" in os.getenv("MAKEFLAGS", ""):
        return GNUmakeBackend()

    return LocalBackend()
```

This is pseudocode, not an existing package API.

In a production implementation, I would separate resource ceilings from allocation backends rather than simply choosing one or the other.

For example, a process could simultaneously be:

```text
running on a 32-core machine
    inside a 16-CPU cgroup
        inside an 8-CPU Slurm allocation
            participating in a GNU Make jobserver
                with 3 currently available slots
```

The effective allocation should never exceed any applicable ceiling. Nested jobservers would have to be explicitly configured to avoid acquiring the same resources twice.

## 9. Going one step further: malleable Python executors

This is where I think your `gnumake-tokenpool` project could become particularly interesting.

Suppose two jobs start on a 16-core machine:

```text
job A: 12 workers
job B:  4 workers
```

After five minutes, job A finishes.

With a fixed-size Python process pool, job B continues using only four workers, leaving twelve CPUs idle.

With a jobserver-aware executor, job B could dynamically increase its parallelism:

```text
time         job A    job B    idle
-----------------------------------
00:00           12        4       0
00:05            0        4      12
00:05            0       16       0
00:10            0        0      16
```

The implementation doesn't necessarily need to resize the underlying Python process pool.

You could create a pool with a maximum of 16 workers but limit the number of submitted, outstanding CPU-intensive tasks according to token availability.

```python
# conceptual pseudocode

while pending_tasks or running_tasks:

    while pending_tasks:
        token = jobclient.try_acquire()

        if token is None:
            break

        future = executor.submit(
            work,
            pending_tasks.pop(),
        )

        running_tasks[future] = token

    # Wait for either a completed task
    # or newly available jobserver tokens.
    wait_for_events()

    for future in completed_tasks():
        token = running_tasks.pop(future)
        jobclient.release(token)
```

With appropriate exception handling and event notification, this also allows jobs to share resources more dynamically.

For very small tasks, I would acquire tokens per batch rather than per individual function call to reduce scheduling overhead. Fairness would still depend on the jobserver's allocation policy.

## 10. What I would implement first

Given that you already maintain `gnumake-tokenpool`, I would start by extending its Python client with three levels of abstraction:

| Level | API | Purpose |
|---|---|---|
| Low level | `acquire()`, `try_acquire()`, `release()` | Individual tokens |
| Medium level | `with acquire_cpus(min=1, max=16)` | Moldable jobs |
| High level | `JobserverProcessPoolExecutor` | Malleable jobs |

I would keep Slurm, environment variables, CPU affinity and cgroup detection in a separate, scheduler-independent layer.

The most immediately useful feature would be:

```python
from jobclient import acquire_cpus

with acquire_cpus() as n:
    ...
```

And for your particular requirement of **at least one CPU, ideally all available CPUs**, the fact that an ordinary blocking POSIX pipe read can return anywhere between one and N bytes means that the core allocation algorithm can be remarkably simple.

The difficult parts are not the allocation algorithm itself, but implicit-token accounting, crash recovery, nested parallelism, backend compatibility and fairness. I haven't verified the current internal implementation of your Python client or tested multi-byte reads against Guildmaster and Steve, so those are the first compatibility checks I would make before implementing it.

---

**Sources:**

- [](https://raw.githubusercontent.com/milahu/gnumake-tokenpool/main/py/readme.md)
- [Slurm Workload Manager - srun](https://slurm.schedmd.com/srun.html?utm_source=chatgpt.com)

## Prompt:
12/20/2026, 10:11:30 AM

# Response annotations:
Each item contains text selected from an earlier Codex response and may include a user comment. Treat items as Annotation 1, Annotation 2, and so on in array order. Use every selection as context and address every comment. For every annotation you address, include `:codex-annotation{index="N" id="ID"}`, where N is its one-based array position and ID is its exact id (omit the id attribute if absent). Do not use unstructured annotation labels.
<response-annotations>
[{"id":"3614cbb2-815d-434a-ab73-b432a1fe0288","text":"Unfortunately, there isn't a universal protocol shared by Slurm, Pueue, GNU Make, Guildmaster and Steve. But you could implement a relatively small abstraction layer over them.","source":{"contentOffsets":{"startOffset":912,"endOffset":1088},"bodyOffsets":{"startOffset":906,"endOffset":1082},"messageId":"f7b411f2-67e5-4869-a72c-69b37abe41cd","startOffset":915,"endOffset":1091}}]
</response-annotations>

## My request:
> Unfortunately, there isn't a universal protocol shared by Slurm, Pueue, GNU Make, Guildmaster and Steve. But you could implement a relatively small abstraction layer over them.

so such a "universal job client" does not yet exist? really? try harder to find such existing projects, ideally implemented in python

## Response:
12/20/2026, 10:11:34 AM

> **⁨Searched⁩ ⁨⁨18⁩ websites⁩**
>
> 
>
> Worked for 13s

:codex-annotation{index="1" id="3614cbb2-815d-434a-ab73-b432a1fe0288"}

I searched more extensively, including PyPI, GitHub, the Linux kernel source tree, ChromiumOS, and HPC scheduler abstraction libraries.

**There are considerably more existing implementations than my previous answer suggested.** In particular, I found a Python implementation in the Linux kernel source tree that implements almost exactly your requested `min_cpus=1, max_cpus=all` allocation strategy, and a Python package implementing something very similar to the `JobserverProcessPoolExecutor` I previously proposed.

I still haven't found a single library combining GNU Make-compatible jobservers, Slurm, Pueue and automatic local resource discovery, but there are several projects worth investigating before writing another implementation.

## 1. Overview of existing projects

| Project | Language | Main functionality | Relevance |
|---|---|---|---|
| Linux `jobserver.py` | Python | Reserve available GNU Make tokens | **Very high** |
| `jobserver` on PyPI | Python | Nestable parallel executor | **Very high** |
| ChromiumOS `zmake.jobserver` | Python | GNU Make jobclient and jobserver | **Very high** |
| `pytest-jobserver` | Python | Machine-wide test parallelism | High |
| `executorlib` | Python | Local, Slurm and Flux executors | High |
| `pysqa` | Python | Universal HPC scheduler adapter | High |
| `submitit` | Python | Automatic Slurm/local selection | High |
| `parallelly` | R | Universal CPU availability discovery | High |
| `olsner/jobclient` | Command-line utility | GNU Make jobclient wrapper | Medium |
| `libjobserver` | C | GNU Make jobserver library | Medium |

## 2. Linux kernel - `tools/lib/python/jobserver.py`

**This is probably the most interesting discovery for your particular use case.**

- [Python library source code](https://github.com/torvalds/linux/blob/master/tools/lib/python/jobserver.py?utm_source=chatgpt.com)
- [Command-line wrapper source code](https://github.com/torvalds/linux/blob/master/scripts/jobserver-exec?utm_source=chatgpt.com)
- [Original patch introducing the class-based implementation](https://lkml.iu.edu/2508.1/11141.html?utm_source=chatgpt.com)
- License: GPL-2.0-or-later
- Approximately 200 lines of Python
- No external Python dependencies

The Linux kernel developers encountered essentially the same problem as you.

They have commands which support internal parallelism, but which do not themselves implement the GNU Make jobserver protocol.

Their solution is a Python wrapper which:

- Discovers the jobserver through `MAKEFLAGS`.
- Supports both inherited pipes and named FIFOs.
- Acquires as many immediately available tokens as possible.
- Includes the implicit token allocated by the parent Make process.
- Communicates the resulting parallelism to the child process.
- Returns the tokens when finished.

This is implemented in a reusable Python context manager called `JobserverExec`. ([GitHub](https://raw.githubusercontent.com/torvalds/linux/master/tools/lib/python/jobserver.py))

You could use the library directly, assuming its directory is on `PYTHONPATH`:

```python
from jobserver import JobserverExec
from concurrent.futures import ProcessPoolExecutor

with JobserverExec() as jobserver:
    num_cpus = jobserver.claim or 1

    with ProcessPoolExecutor(max_workers=num_cpus) as pool:
        results = list(pool.map(work, inputs))
```

Or use the existing command-line wrapper without modifying most of your Python application:

```bash
scripts/jobserver-exec python script.py
```

Inside `script.py`:

```python
import os

num_cpus = int(os.environ.get("PARALLELISM", 1))
```

It even supports substituting the parallelism directly into command-line arguments:

```bash
scripts/jobserver-exec python script.py -j %PARALLELISM%
```

### Interesting implementation detail

The Linux implementation reopens inherited pipe descriptors through `/proc/self/fd/` to obtain an independent nonblocking file description.

Conceptually:

```python
reader = os.open(
    f"/proc/self/fd/{reader}",
    os.O_RDONLY | os.O_NONBLOCK,
)
```

It then reads tokens in batches of eight until the pipe would block. ([GitHub](https://raw.githubusercontent.com/torvalds/linux/master/tools/lib/python/jobserver.py))

This addresses precisely the issue of changing `O_NONBLOCK` on a shared open file description that I mentioned previously.

### Limitations

There is one important incompatibility with your machine-wide jobserver idea: the implementation assumes that the current process already owns an implicit token.

It therefore effectively implements:

```python
num_cpus = 1 + len(acquired_tokens)
```

For independently started processes sharing a machine-wide jobserver, you would instead need to acquire the first token explicitly, unless an external launcher has already reserved it.

Nevertheless, this is an existing upstream Linux implementation of almost exactly the allocation algorithm you described.

## 3. Python `jobserver` - a nestable parallel executor

**Package:** [pypi.org/project/jobserver](https://pypi.org/project/jobserver/?utm_source=chatgpt.com)

```bash
pip install jobserver
```

This project is particularly interesting because it already implements much of the higher-level Python API I suggested in my previous response.

```python
from jobserver import Jobserver

jobserver = Jobserver()

future = jobserver(len, (0, 1, 2))

print(future.result())
```

Its design is inspired by the GNU Make jobserver, and its main distinguishing feature is that parallel work can itself submit parallel work while sharing the same resource constraints.

It also provides:

- Futures and callbacks.
- Nested parallelism.
- Custom resource availability conditions, including memory availability.
- Detection of workers exiting without returning results.
- An executor-compatible interface called `JobserverExecutor`.

The latter is specifically intended as an alternative to `concurrent.futures.ProcessPoolExecutor`. ([PyPI](https://pypi.org/project/jobserver/?utm_source=chatgpt.com))

This is effectively the kind of interface I was proposing:

```python
from jobserver import JobserverExecutor
```

**Important distinction:** being inspired by the GNU Make protocol does not necessarily mean supporting an existing external GNU Make jobserver.

I could verify its nested resource-sharing design, but not that it can attach to an arbitrary external `MAKEFLAGS` jobserver, Guildmaster or Steve. I would investigate that before adopting it.

Also note that this PyPI package and the Linux kernel's `jobserver.py` are separate projects with the same Python module name.

## 4. ChromiumOS - `zmake.jobserver`

**Source code:** [chromiumos/platform/ec/zephyr/zmake/zmake/jobserver.py](https://chromium.googlesource.com/chromiumos/platform/ec/+/HEAD/zephyr/zmake/zmake/jobserver.py?utm_source=chatgpt.com)

**Tests:** [test_jobserver.py](https://chromium.googlesource.com/chromiumos/platform/ec/%2B/aaf764acb45f9e4722a6e433f930a1fe64f92a33/zephyr/zmake/tests/test_jobserver.py?utm_source=chatgpt.com)

Google's ChromiumOS embedded-controller build infrastructure contains another Python implementation of both the GNU Make jobserver and jobclient.

The tests exercise classes named:

```python
GNUMakeJobClient
GNUMakeJobServer
```

Including automatic client construction from environment variables:

```python
import zmake.jobserver

client = zmake.jobserver.GNUMakeJobClient.from_environ()
```

And creation of an independent server:

```python
server = zmake.jobserver.GNUMakeJobServer(jobs=16)
```

The tests also explicitly account for GNU Make's implicit token and inherited file descriptors. ([chromium.googlesource.com](https://chromium.googlesource.com/chromiumos/platform/ec/%2B/aaf764acb45f9e4722a6e433f930a1fe64f92a33/zephyr/zmake/tests/test_jobserver.py?utm_source=chatgpt.com))

This is probably one of the most directly comparable projects to your `gnumake-tokenpool`.

Unlike a standalone PyPI library, however, it is part of a larger build system. I verified the relevant test implementation, but not the complete current API or support for arbitrary machine-wide FIFO providers.

## 5. `pytest-jobserver` - an existing machine-wide Python jobclient

**Package:** [pypi.org/project/pytest-jobserver](https://pypi.org/project/pytest-jobserver/?utm_source=chatgpt.com)

```bash
pip install pytest-jobserver pytest-xdist
```

Example:

```bash
pytest -n16 --jobserver /opt/jobserver
```

Alternatively:

```bash
export PYTEST_JOBSERVER=/opt/jobserver

pytest -n16
```

This is a particularly interesting implementation because it explicitly supports a named POSIX jobserver pipe, independently of being launched by GNU Make.

It also supports discovering a jobserver through:

```text
CARGO_MAKEFLAGS
MAKEFLAGS
MFLAGS
```

Rather than allocating a fixed number of workers at startup, it wraps individual test executions with jobserver resource acquisition. There are limitations concerning inherited file descriptors when combined with `pytest-xdist`. ([PyPI](https://pypi.org/project/pytest-jobserver/?utm_source=chatgpt.com))

Conceptually, its architecture is:

```text
pytest invocation A ──┐
                      │
pytest invocation B ──┼── /opt/jobserver
                      │
pytest invocation C ──┘
```

This is a real-world implementation of the cooperative machine-wide scheduling model you're interested in.

Unfortunately, its public interface is specific to pytest.

## 6. `executorlib` - universal Python executor abstraction

**Documentation:** [executorlib.readthedocs.io](https://executorlib.readthedocs.io/en/latest/?utm_source=chatgpt.com)

**Package:** [pypi.org/project/executorlib](https://pypi.org/project/executorlib/?utm_source=chatgpt.com)

```bash
pip install executorlib
```

For HPC scheduler support:

```bash
pip install 'executorlib[cluster]'
```

This is probably the closest existing project to a universal Python **execution** client.

It provides five interchangeable executor implementations:

| Executor | Backend |
|---|---|
| `SingleNodeExecutor` | Local subprocesses |
| `SlurmClusterExecutor` | Slurm `sbatch` |
| `SlurmJobExecutor` | Slurm `srun` |
| `FluxClusterExecutor` | Flux `submit` |
| `FluxJobExecutor` | Flux `run` |

All expose a common `submit()` and `map()` interface. ([PyPI](https://pypi.org/project/executorlib/?utm_source=chatgpt.com))

Example:

```python
from executorlib import SingleNodeExecutor

def work(x):
    return x * x

with SingleNodeExecutor() as executor:
    results = list(executor.map(work, range(100)))
```

Switching to Slurm is mostly a matter of changing the executor:

```python
from executorlib import SlurmJobExecutor
```

It also supports resource requirements per function call:

```python
future = executor.submit(
    work,
    42,
    resource_dict={"cores": 4},
)
```

This is substantially more sophisticated than a simple CPU-count discovery library.

However, its abstraction is based on submitting work to executors, rather than acquiring tokens for the current Python process. I found no documented GNU Make jobserver backend or minimum-to-maximum CPU negotiation.

## 7. `pysqa` - Python Simple Queuing System Adapter

**Repository:** [github.com/pyiron/pysqa](https://github.com/pyiron/pysqa?utm_source=chatgpt.com)

**Documentation:** [pysqa.readthedocs.io](https://pysqa.readthedocs.io/en/latest/?utm_source=chatgpt.com)

```bash
pip install pysqa
```

This is a relatively lightweight Python abstraction over multiple queueing systems.

Supported schedulers include:

```text
Flux
LSF
MOAB
SGE
SLURM
TORQUE
```

The API provides operations such as:

```python
from pysqa import QueueAdapter

queue = QueueAdapter()
```

```python
queue.submit_job(...)
queue.get_queue_status(...)
queue.delete_job(...)
```

It deliberately avoids introducing another daemon, database or workflow engine. Backend commands are configured using submission templates. ([pysqa.readthedocs.io](https://pysqa.readthedocs.io/en/latest/?utm_source=chatgpt.com))

It is also used internally by `executorlib`.

If your goal were a universal replacement for:

```bash
sbatch
qsub
pueue add
tsp
```

then this would be a particularly interesting starting point.

But it doesn't appear to implement the in-process resource acquisition API you're looking for.

## 8. `submitit` - automatic backend detection

**Repository:** [github.com/facebookincubator/submitit](https://github.com/facebookincubator/submitit?utm_source=chatgpt.com)

**Documentation:** [Submitit documentation](https://facebookincubator.github.io/submitit/?utm_source=chatgpt.com)

```bash
pip install submitit
```

Developed by Facebook/Meta, this library provides an `AutoExecutor` which automatically selects between Slurm and local execution.

```python
import submitit

executor = submitit.AutoExecutor(folder="logs")

executor.update_parameters(
    cpus_per_task=8,
    timeout_min=60,
)

job = executor.submit(work, 42)

result = job.result()
```

Its automatic selection is based on the availability of `srun`. ([facebookincubator.github.io](https://facebookincubator.github.io/submitit/?utm_source=chatgpt.com))

This is relevant because it demonstrates an established Python project implementing automatic scheduler selection behind a common application-facing API.

However, it still uses fixed CPU requests rather than opportunistic token acquisition.

## 9. R's `parallelly` - a surprisingly relevant project

**Package:** [CRAN parallelly](https://cran.r-project.org/web/packages/parallelly/parallelly.pdf?utm_source=chatgpt.com#page=8)

**Repository:** [github.com/futureverse/parallelly](https://github.com/futureverse/parallelly?utm_source=chatgpt.com)

Although implemented in R rather than Python, this is worth investigating for its `availableCores()` function.

```r
library(parallelly)

n <- availableCores()
```

This project attempts to answer the question:

> How many CPU cores am I actually allowed to use in my current execution environment?

It includes scheduler-specific discovery mechanisms, including Slurm and Grid Engine environment variables, in addition to operating-system resource discovery. ([cran.r-project.org](https://cran.r-project.org/web/packages/parallelly/parallelly.pdf?utm_source=chatgpt.com#page=8))

This is essentially the resource-discovery half of your proposed universal jobclient.

It doesn't reserve those resources, but its backend detection design is relevant for a Python equivalent.

## 10. Other GNU Make-compatible jobclients

Two additional implementations worth looking at, even though they are not Python libraries:

### `olsner/jobclient`

**Repository:** [github.com/olsner/jobclient](https://github.com/olsner/jobclient?utm_source=chatgpt.com)

A GNU Make jobserver and command-line client intended particularly for shell scripts.

It also discusses the complications introduced by GNU Make's implicit token and how shell-script wrappers can accidentally waste one unit of parallelism. ([GitHub](https://github.com/olsner/jobclient?utm_source=chatgpt.com))

### `libjobserver`

**Documentation:** [code.malloc.fr/libjobserver](https://code.malloc.fr/libjobserver/README.html?utm_source=chatgpt.com)

A small C library implementing GNU Make-compatible parallel job management, licensed under LGPLv3.

Potentially interesting if you want to share a native implementation between Python, C, C++ and other languages. ([code.malloc.fr](https://code.malloc.fr/libjobserver/README.html?utm_source=chatgpt.com))

## 11. What actually seems to be missing?

After comparing these projects, I would distinguish three different abstractions which are commonly conflated.

| Abstraction | Question | Existing implementations |
|---|---|---|
| Resource discovery | How many CPUs am I allowed to use? | `parallelly`, `joblib`, `loky` |
| Resource acquisition | How many CPUs can I reserve right now? | Linux `jobserver.py`, `gnumake-tokenpool`, `zmake.jobserver` |
| Work submission | Can a scheduler execute this function for me? | `executorlib`, `pysqa`, `submitit` |

Your use case is primarily **resource acquisition**, with automatic resource discovery and backend selection.

In particular, you want something like:

```python
from jobclient import acquire_cpus

with acquire_cpus(min=1, max=None) as n:
    do_expensive_work(n)
```

Without surrendering control of execution to an external framework.

That last requirement excludes a surprisingly large number of existing HPC libraries, because they generally want you to submit your Python function to their executor.

Based on the documented functionality I found:

| Feature | Linux `jobserver.py` | PyPI `jobserver` | `executorlib` | `submitit` | Desired library |
|---|---:|---:|---:|---:|---:|
| Python | ✓ | ✓ | ✓ | ✓ | ✓ |
| Context manager for CPU reservation | ✓ | - | - | - | ✓ |
| External GNU Make jobserver | ✓ | Unverified | - | - | ✓ |
| Named FIFO | ✓ | Unverified | - | - | ✓ |
| Slurm integration | - | - | ✓ | ✓ | ✓ |
| Automatic backend selection | Limited | Unverified | - | ✓ | ✓ |
| Opportunistic CPU allocation | ✓¹ | Unverified | - | - | ✓ |
| Executor interface | - | ✓ | ✓ | ✓ | Optional |
| Current-process resource acquisition | ✓ | Unverified | - | - | ✓ |

¹ Assumes an existing implicit token.

A dash means I didn't find documented support, not that I conclusively established its absence.

## 12. What I would investigate next for `gnumake-tokenpool`

Of all these projects, I would prioritize reading the source code of these four:

| Priority | Project | What to investigate |
|---|---|---|
| 1 | [Linux jobserver.py](https://raw.githubusercontent.com/torvalds/linux/master/tools/lib/python/jobserver.py) | Greedy acquisition of all available CPU tokens |
| 2 | [PyPI jobserver](https://pypi.org/project/jobserver/?utm_source=chatgpt.com) | Nested parallelism and executor implementation |
| 3 | [ChromiumOS zmake.jobserver](https://chromium.googlesource.com/chromiumos/platform/ec/+/HEAD/zephyr/zmake/zmake/jobserver.py?utm_source=chatgpt.com) | Alternative Python jobclient implementation |
| 4 | [executorlib](https://executorlib.readthedocs.io/en/latest/?utm_source=chatgpt.com) | Interchangeable scheduler backends |

My revised conclusion is that **your proposed universal jobclient exists in several pieces, including some remarkably close implementations, but I haven't located the complete combination in a single existing Python library.**

In particular, the Linux kernel implementation demonstrates that your proposed range-allocation strategy is not merely theoretical. It is already used in mainstream Linux build infrastructure.

I haven't installed or runtime-tested these packages, nor exhaustively searched every public source repository. So I wouldn't claim that a universal implementation definitively does not exist. But I would certainly study the existing Linux `JobserverExec` implementation before writing another one from scratch.

---

**Sources:**

- [](https://raw.githubusercontent.com/torvalds/linux/master/tools/lib/python/jobserver.py)
- [jobserver · PyPI](https://pypi.org/project/jobserver/?utm_source=chatgpt.com)
- [zephyr/zmake/tests/test_jobserver.py - chromiumos/platform/ec - Git at Google](https://chromium.googlesource.com/chromiumos/platform/ec/%2B/aaf764acb45f9e4722a6e433f930a1fe64f92a33/zephyr/zmake/tests/test_jobserver.py?utm_source=chatgpt.com)
- [pysqa — pysqa](https://pysqa.readthedocs.io/en/latest/?utm_source=chatgpt.com)
- [submitit 1.5.4 documentation](https://facebookincubator.github.io/submitit/?utm_source=chatgpt.com)
- [parallelly: Enhancing the 'parallel' Package](https://cran.r-project.org/web/packages/parallelly/parallelly.pdf?utm_source=chatgpt.com#page=8)
- [GitHub - olsner/jobclient: GNU make jobserver and client for e.g. shell scripts · GitHub](https://github.com/olsner/jobclient?utm_source=chatgpt.com)
- [libjobserver – v0.2.0](https://code.malloc.fr/libjobserver/README.html?utm_source=chatgpt.com)

## Prompt:
12/20/2026, 10:31:36 AM

# Response annotations:
Each item contains text selected from an earlier Codex response and may include a user comment. Treat items as Annotation 1, Annotation 2, and so on in array order. Use every selection as context and address every comment. For every annotation you address, include `:codex-annotation{index="N" id="ID"}`, where N is its one-based array position and ID is its exact id (omit the id attribute if absent). Do not use unstructured annotation labels.
<response-annotations>
[{"id":"e6f8645d-2f8b-47b6-a825-5389f18ccc6e","text":"In particular, the Linux kernel implementation demonstrates that your proposed range-allocation strategy is not merely theoretical. It is already used in mainstream Linux build infrastructure.","source":{"contentOffsets":{"startOffset":14211,"endOffset":14403},"bodyOffsets":{"startOffset":14040,"endOffset":14232},"messageId":"ea9b6758-c300-43b8-a190-b06e73287dfa","startOffset":14259,"endOffset":14451}}]
</response-annotations>

## My request:
> In particular, the Linux kernel implementation demonstrates that your proposed range-allocation strategy is not merely theoretical. It is already used in mainstream Linux build infrastructure.

let me expand a bit on my expectations to a jobserver regarding "moldable job scheduling", where the jobclient says "I need 1–16 CPUs. Allocate whatever is available when I start". if a jobserver allocates all CPU cores to a job, then all CPU cores should stay allocated to that job, as long as that job is running, so the jobserver should actively monitor the jobclient (and the job the jobclient is running), and only if the CPU load of a job drops to zero for some time (lets say for longer than 60 seconds) then the jobserver should assume "this jobclient has crashed, so its aquired tokes are lost, so i add new tokens, so i can start/unblock other jobclients". specifically, the jobserver should not monitor the CPU load to do something like "this jobclient requested 8 CPU slots but it is using only 4 CPU slots so let me revoke 4 CPU slots" because the jobclient's CPU load can jump from 4 CPU cores to 8 CPU cores in the future, so to keep things simple, the jobserver should keep its "promise" of 8 CPU cores as long as the jobclient is running. i expect that all the complex "jobservers" (slurm, flux, ...) already implement this logic

so... what is missing here? i just need a "stupid python library" that "magically just works" with all the mainstream "jobservers", so i can simply call a blocking function like
```
def main():
  # check if some machine-level "jobserver" is running in this environment
  # if yes, request a CPU slot and wait until we get a CPU slot
  # if no, just use all CPU cores
  num_cpu_cores = maybe_wait_for_cpu_slot()
  # run my CPU-intensive task
  my_job(num_cpu_cores)
```

## Response:
12/20/2026, 10:31:39 AM

:codex-annotation{index="1" id="e6f8645d-2f8b-47b6-a825-5389f18ccc6e"}

With these additional requirements, I think your desired abstraction is considerably simpler than the universal executor frameworks we discussed earlier.

You don't need a distributed computing framework, a workflow engine, a task queue, a Python executor or even a mechanism for submitting jobs.

**You need a scheduler-independent, blocking CPU resource reservation library with process-lifetime reservations.**

Your existing Python application should remain responsible for executing the actual computation.

## 1. Your desired API

I would consider this a perfectly reasonable API:

```python
from jobclient import maybe_wait_for_cpu_slot

def main():
    num_cpu_cores = maybe_wait_for_cpu_slot()
    my_job(num_cpu_cores)
```

Or, with optional constraints:

```python
num_cpu_cores = maybe_wait_for_cpu_slot(
    min_cpus=1,
    max_cpus=16,
)
```

The semantics would be:

- Automatically discover an applicable machine-level jobserver.
- If no jobserver exists, return the number of locally available CPUs.
- Otherwise, block until at least `min_cpus` become available.
- Acquire as many available CPUs as possible, up to `max_cpus`.
- Guarantee that allocation for the lifetime of the process.
- Never revoke resources based on temporary underutilization.
- Automatically release resources when the process terminates, including abnormal termination where supported by the backend.

No changes to the application's internal parallelization logic should be necessary, other than respecting the returned CPU count.

## 2. Regarding your expectations of the jobserver

I agree with your distinction between **resource allocation and resource utilization**.

Suppose a job receives eight CPU slots:

| Time | Allocated CPUs | Utilized CPUs | CPUs available to other jobs on a 16-core machine |
|---|---:|---:|---:|
| 12:00 | 8 | 8 | 8 |
| 12:01 | 8 | 4 | 8 |
| 12:02 | 8 | 1 | 8 |
| 12:03 | 8 | 0 | 8 |
| 12:04 | 8 | 8 | 8 |
| 12:05 | Job finished | 0 | 16 |

The allocation should remain constant regardless of instantaneous CPU utilization.

This is broadly how conventional non-preemptive, non-oversubscribed resource scheduling works in systems such as Slurm and Flux, subject to their scheduling policies, time limits and administrative configuration.

However, I would change one aspect of your proposed crash detection.

### Zero CPU utilization is not evidence of a crash

A legitimate CPU-intensive application might spend several minutes:

- Waiting for disk I/O.
- Downloading input data.
- Waiting for a subprocess.
- Waiting for a filesystem lock.
- Waiting for network access.
- Sleeping between computation phases.
- Being suspended through `SIGSTOP`.

A crashed process, on the other hand, generally no longer exists.

Therefore, the server should monitor **process or job liveness**, not CPU utilization, to reclaim lost tokens.

Linux already provides several mechanisms for doing this reliably.

| Mechanism | Detects | Suitable for automatic token recovery |
|---|---|---|
| CPU utilization monitoring | Inactivity | No |
| `kill(pid, 0)` | PID existence | Limited, PID reuse |
| `pidfd_open()` | Process termination | Yes |
| Unix socket disconnect | Connection termination | Yes, with correct ownership |
| Anonymous pipe EOF | All writer descriptors closed | Yes, with correct ownership |
| `flock()` | Release of an open-file-description lock | Yes |
| cgroup v2 `populated` | Entire process tree becoming empty | Yes |
| Explicit heartbeat | Unresponsive clients | With lease-expiration semantics |

For your particular problem, I would prefer cgroup lifecycle monitoring or kernel-managed resource ownership.

If you also want to detect genuinely hung jobs, a configurable inactivity watchdog could be useful. But the scheduler should terminate or otherwise disable the old job before reallocating its resources. Otherwise, a temporarily inactive job could resume and violate the allocation guarantee.

## 3. What is actually missing from existing jobservers?

The main obstacle is not allocation lifetime. It is the interface through which an independently started process requests resources for itself.

Consider these two architectures.

### Conventional HPC scheduler architecture

```text
user
  │
  └── scheduler submission client
        │
        └── scheduler daemon
              │
              ├── allocate resources
              │
              └── start python script.py
                    │
                    └── discover allocated CPUs
```

### Your desired architecture

```text
user
  │
  └── python script.py
        │
        ├── discover scheduler daemon
        │
        ├── request resources
        │
        ├── wait for allocation
        │
        ├── perform computation
        │
        └── exit
```

These are fundamentally different interfaces.

Slurm and Flux are primarily designed around the former architecture. GNU Make-compatible jobservers are considerably closer to the latter.

That is why existing scheduler abstraction libraries tend to expose:

```python
scheduler.submit(my_function)
```

rather than:

```python
n = scheduler.acquire_cpus()
my_function(n)
```

It is not simply a question of somebody implementing the right Python bindings. Some schedulers don't natively provide the operation you want for an already-running, independently launched process.

## 4. Which existing backends could support your API?

| Backend | Discover existing allocation | Request resources from current process | Stable allocation | Automatic crash recovery |
|---|---|---|---|---|
| GNU Make FIFO | Yes | Yes | Yes | Not inherently |
| GNU Make inherited pipes | Yes | Yes | Yes | Not inherently |
| Guildmaster | Yes, if configured | Yes | Expected | Implementation-dependent |
| Steve | Yes, if configured | Yes | Expected | Implementation-dependent |
| Slurm | Yes | Requires allocation integration | Normally | Scheduler-managed jobs |
| Flux | Yes | Requires allocation integration | Normally | Scheduler-managed jobs |
| Pueue | Limited | Not natively | Queue concurrency | Managed job lifecycle |
| Task Spooler | Limited | Via wrapper | Yes | Managed job lifecycle |
| Linux CPU affinity | Yes | No | Configuration-dependent | N/A |
| Linux cgroups | Yes | Not a reservation service | Configuration-dependent | N/A |

The most important distinction is that, for Slurm and Flux, your Python library can easily **consume an existing allocation**, but acquiring an allocation for the current process without going through the scheduler's normal execution mechanism is a different problem.

For example, obtaining a Slurm allocation does not magically move your existing Python process onto an allocated compute node or into the corresponding scheduler-managed cgroup.

## 5. A particularly simple solution: POSIX record locking

There is another approach that I think is worth considering specifically for your single-machine use case.

**You might not need a jobserver daemon at all.**

Linux already implements blocking, process-associated resource allocation with automatic crash recovery through POSIX file record locks.

See `fcntl(2)`, specifically:

```text
F_SETLK
F_SETLKW
F_GETLK
```

And, on Linux, open-file-description locks:

```text
F_OFD_SETLK
F_OFD_SETLKW
F_OFD_GETLK
```

Imagine a file representing the CPU slots of your machine:

```text
/run/jobserver/cpus

byte offset
 0   CPU slot 0
 1   CPU slot 1
 2   CPU slot 2
 3   CPU slot 3
 ...
15   CPU slot 15
```

Each jobclient obtains exclusive locks on individual byte ranges.

```text
                  CPU slots
          0123456789ABCDEF

job A     XXXXXXXX........
job B     ........XXXX....
job C     ............XXXX
```

When job A terminates, the kernel releases its locks.

```text
                  CPU slots
          0123456789ABCDEF

job A     terminated
job B     ........XXXX....
job C     ............XXXX
available XXXXXXXX........
```

This gives you several desirable properties essentially for free:

- No userspace jobserver daemon.
- No polling of CPU utilization.
- No heartbeat protocol.
- No persistent token accounting database.
- Automatic release on process termination, subject to descriptor ownership.
- Stable reservations while locks are held.
- No possibility of creating extra tokens by accidentally releasing a token twice.

You would still need an allocation algorithm and a mechanism to efficiently wait for *any* slot rather than one particular byte range.

There are also important differences between traditional POSIX process locks and Linux open-file-description locks, especially regarding `fork()`, `close()` and descriptor inheritance.

But conceptually, this is remarkably close to your requirements.

## 6. Another overlooked solution: System V semaphores

Actually, there is an even more directly applicable existing Linux primitive.

**System V semaphores with `SEM_UNDO`.**

Unlike POSIX named semaphores, System V semaphores have an operation flag explicitly designed to undo resource acquisitions when a process terminates.

The relevant system call is `semop(2)`.

For example:

```c
struct sembuf operation = {
    .sem_num = 0,
    .sem_op = -1,
    .sem_flg = SEM_UNDO
};

semop(semid, &operation, 1);
```

This operation:

- Acquires one semaphore unit.
- Blocks if no units are available.
- Records an undo adjustment associated with the process.
- Automatically restores the unit when the process terminates.

It even works when the process is killed with `SIGKILL`.

Furthermore, System V semaphores support atomic acquisition of multiple units:

```c
.sem_op = -8
```

This means the kernel can wait until all eight requested units are available without partially acquiring them.

That solves the multi-token deadlock problem we discussed earlier.

### Existing Python bindings: `sysv_ipc`

- [PyPI: sysv_ipc](https://pypi.org/project/sysv-ipc/)
- [Upstream documentation](https://semanchuk.com/philip/sysv_ipc/)
- [Linux semop(2) documentation](https://man7.org/linux/man-pages/man2/semop.2.html)

The Python bindings expose:

```python
semaphore.acquire()
semaphore.release()

semaphore.block = True
semaphore.undo = True
```

The `undo` property is precisely the feature relevant to your lost-token problem.

A machine-wide jobserver could therefore be implemented using a single kernel semaphore initialized to the number of available CPU slots.

```text
                  Linux kernel
             ┌────────────────────┐
             │ System V semaphore │
             │                    │
             │ initial value: 16  │
             │ current value:  4  │
             └────────────────────┘
                  ▲          ▲
                  │          │
             Python A    Python B
              owns 8      owns 4
```

There is no userspace server process in this architecture. The Linux kernel is the jobserver.

## 7. A minimal Python implementation of your desired function

Using `sysv_ipc`, your desired API could be implemented approximately as follows.

```python
# jobclient.py

import os
import sysv_ipc

JOBSERVER_KEY = 0x4A4F4253

def maybe_wait_for_cpu_slot(
    min_cpus=1,
    max_cpus=None,
):
    local_cpus = len(os.sched_getaffinity(0))

    if max_cpus is None:
        max_cpus = local_cpus
    else:
        max_cpus = min(max_cpus, local_cpus)

    if not 1 <= min_cpus <= max_cpus:
        raise ValueError("invalid CPU range")

    try:
        sem = sysv_ipc.Semaphore(JOBSERVER_KEY)
    except sysv_ipc.ExistentialError:
        # No machine-wide jobserver configured.
        return max_cpus

    # Automatically release acquired resources on exit.
    sem.undo = True

    # Wait until our minimum requirement is satisfied.
    sem.block = True
    sem.acquire(delta=min_cpus)

    acquired = min_cpus

    # Opportunistically acquire additional resources.
    sem.block = False

    while acquired < max_cpus:
        try:
            sem.acquire()
        except sysv_ipc.BusyError:
            break

        acquired += 1

    return acquired
```

The corresponding server initialization is almost trivial:

```python
# jobserver-init.py

import os
import sysv_ipc

JOBSERVER_KEY = 0x4A4F4253

num_cpus = len(os.sched_getaffinity(0))

sem = sysv_ipc.Semaphore(
    JOBSERVER_KEY,
    flags=sysv_ipc.IPC_CREX,
    mode=0o660,
    initial_value=num_cpus,
)

print(f"initialized jobserver with {num_cpus} CPUs")
```

Your actual application:

```python
from jobclient import maybe_wait_for_cpu_slot

def main():
    num_cpu_cores = maybe_wait_for_cpu_slot()
    my_job(num_cpu_cores)

if __name__ == "__main__":
    main()
```

No context manager. No daemon. No explicit release. No `atexit` handler.

The kernel handles the process-lifetime resource reservation.

I have not runtime-tested this example against the current `sysv_ipc` package. It is a prototype illustrating the design, not a production-ready library.

There are some important limitations:

- The function should only be called once per process unless repeated reservations are explicitly intended.
- The configured minimum must not exceed the semaphore's total capacity.
- The process owning the reservation must remain alive while its workers are running. `SEM_UNDO` adjustments are not ordinarily inherited across `fork()`.
- If the parent crashes while its workers survive, the reservation can be returned prematurely.
- Multiple clients greedily acquiring additional tokens have no guaranteed fairness.
- All participating processes must share the same IPC namespace.
- This is cooperative scheduling, not kernel-enforced CPU utilization control.
- The example considers CPU affinity but not cgroup CPU bandwidth quotas.
- The semaphore key, permissions and initialization lifecycle need proper system-level configuration.

Nevertheless, for a cooperative single-machine scheduler, this is a particularly attractive foundation.

## 8. What a universal jobclient should actually implement

I would separate the backends into three categories.

```text
jobclient
│
├── Reservation backends
│   ├── GNU Make jobserver
│   ├── System V semaphore
│   ├── File locking
│   └── Unix socket jobserver
│
├── Existing allocation backends
│   ├── Slurm
│   ├── Flux
│   └── Explicit environment variables
│
└── Local resource discovery
    ├── CPU affinity
    ├── cgroup CPU quota
    └── Operating system CPU count
```

The public interface remains exactly the same regardless of backend:

```python
n = maybe_wait_for_cpu_slot()
```

Internally, the implementation might look like this:

```python
def maybe_wait_for_cpu_slot(
    min_cpus=1,
    max_cpus=None,
):
    limit = discover_local_cpu_limit(max_cpus)

    # Respect existing scheduler allocations.
    limit = apply_slurm_limits(limit)
    limit = apply_flux_limits(limit)

    # Discover an applicable reservation service.
    backend = discover_jobserver()

    if backend is None:
        return limit

    return backend.acquire(
        min_cpus=min_cpus,
        max_cpus=limit,
    )
```

The tricky part is establishing when a reservation service is applicable, especially when nested inside an existing scheduler allocation. Automatically attaching to every detectable service could cause double accounting or deadlocks.

I would therefore support an optional environment variable for explicit configuration:

```bash
export JOBSERVER_AUTH="sysv:0x4A4F4253"
```

```bash
export JOBSERVER_AUTH="fifo:/run/jobserver/fifo"
```

```bash
export JOBSERVER_AUTH="unix:/run/jobserver/socket"
```

And otherwise automatically recognize established conventions such as `MAKEFLAGS` and `SLURM_CPUS_PER_TASK`.

## 9. What about an existing universal Python library?

I still cannot identify an established Python library implementing precisely this combination of transparent discovery, blocking resource acquisition and process-lifetime reservations across all the schedulers you mentioned.

I haven't conducted another live repository search in this turn, so that conclusion remains based on the earlier investigation rather than an exhaustive new search.

However, I think we have identified a more precise description of what you're looking for:

**A scheduler-independent, process-scoped, weighted counting semaphore with automatic crash recovery and opportunistic partial acquisition.**

That is a much smaller problem than general-purpose job scheduling.

For your own NixOS machine, I would seriously consider **System V semaphores with `SEM_UNDO`** before implementing another userspace jobserver daemon. Unlike GNU Make's pipe-based protocol, the kernel already maintains the resource ownership information needed to recover tokens after abnormal process termination.

Your existing `gnumake-tokenpool` could then provide the GNU Make-compatible backend of a more general `jobclient` Python package, while the application's entire interaction with that package could remain just one line:

```python
num_cpu_cores = maybe_wait_for_cpu_slot()
```

## Prompt:
12/20/2026, 10:40:07 AM

# Response annotations:
Each item contains text selected from an earlier Codex response and may include a user comment. Treat items as Annotation 1, Annotation 2, and so on in array order. Use every selection as context and address every comment. For every annotation you address, include `:codex-annotation{index="N" id="ID"}`, where N is its one-based array position and ID is its exact id (omit the id attribute if absent). Do not use unstructured annotation labels.
<response-annotations>
[{"id":"d7868e13-0d69-4bc8-a1fa-10e3ce9e3ef1","text":"However, I think we have identified a more precise description of what you're looking for:\n\nA scheduler-independent, process-scoped, weighted counting semaphore with automatic crash recovery and opportunistic partial acquisition.","source":{"contentOffsets":{"startOffset":14536,"endOffset":14763},"bodyOffsets":{"startOffset":14372,"endOffset":14599},"messageId":"105b4656-e001-41b9-916e-a4992d24e1d7","startOffset":14566,"endOffset":14793}}]
</response-annotations>

## My request:
> However, I think we have identified a more precise description of what you're looking for:\
> \
> A scheduler-independent, process-scoped, weighted counting semaphore with automatic crash recovery and opportunistic partial acquisition.

try again to find existing implementations of such a "universal jobclient in python"

## Response:
12/20/2026, 10:40:12 AM

> **⁨Searched⁩ ⁨⁨7⁩ websites⁩**
>
> 
>
> Worked for 14s

:codex-annotation{index="1" id="d7868e13-0d69-4bc8-a1fa-10e3ce9e3ef1"}

**I found a remarkably close match this time: `leasehold`.** It implements almost exactly your requested resource acquisition semantics, including minimum-maximum CPU slot requests, blocking acquisition, automatic daemon discovery, crash recovery and non-elastic reservations.

The alternative search terms that proved useful were **resource leasing**, **admission control**, **weighted semaphore** and **CPU slot reservation**, rather than simply *jobserver*.

## 1. Leasehold

- **Repository:** [github.com/chalkworth/leasehold](https://github.com/chalkworth/leasehold?utm_source=chatgpt.com)
- **Documentation:** [docs/reference.md](https://github.com/chalkworth/leasehold/blob/main/docs/reference.md?utm_source=chatgpt.com)
- **Python package:** [pypi.org/project/leasehold](https://pypi.org/project/leasehold/)
- **Language:** Python ≥ 3.12
- **License:** Apache-2.0
- **Platform:** Linux
- **Development status:** Alpha

Interestingly, the project is motivated by multiple coding agents independently starting CPU-intensive commands on the same machine, but the underlying problem is exactly the same as yours.

It explicitly compares itself to GNU Parallel, Task Spooler, Pueue, Guildmaster, Steve, Slurm, HTCondor and Nomad. ([PyPI](https://pypi.org/project/leasehold/))

### Python API

According to the upstream development documentation, your application could look like this:

```python
import os
import leasehold

def main():
    max_cpus = len(os.sched_getaffinity(0))

    with leasehold.lease((1, max_cpus)) as lease:
        n = lease.weight if lease.held else max_cpus
        my_job(n)
```

**This is an existing API, not another hypothetical API that I'm proposing.**

The documented Python interface supports tuples representing a minimum and maximum resource request, synchronous waiting, automatic lease renewal, automatic daemon discovery and running without a reservation when no daemon is available. ([GitHub](https://raw.githubusercontent.com/chalkworth/leasehold/main/docs/reference.md))

There is an important version caveat: I verified these features against the upstream `main` documentation. The PyPI page I retrieved lists version 0.4.0, while the development documentation already describes features from later versions. I haven't established which published release first includes the complete range-request API.

### Comparison with your requirements

| Requirement | Leasehold |
|---|---|
| Implemented in Python | ✅ |
| Machine-wide jobserver | ✅ |
| Per-user jobserver | ✅ |
| Automatic daemon discovery | ✅ |
| Blocking resource acquisition | ✅ |
| Minimum CPU request | ✅ |
| Maximum CPU request | ✅ |
| Opportunistic partial allocation | ✅ |
| Stable allocation throughout execution | ✅ Non-elastic leases |
| No revocation based on CPU underutilization | ✅ Normal work leases |
| Automatic crash recovery | ✅ Lease expiration |
| Fallback when no daemon exists | ✅ |
| No need to submit Python functions to an executor | ✅ |
| Additional memory reservations | ✅ |
| systemd integration | ✅ |
| GNU Make jobserver generation | ✅ |
| Attach to an existing GNU Make jobserver | Not verified |
| Slurm backend | Not found |
| Flux backend | Not found |
| Pueue backend | Not found |

These capabilities are documented in the project's reference manual and package description. ([GitHub](https://raw.githubusercontent.com/chalkworth/leasehold/main/docs/reference.md))

## 2. It implements precisely your distinction between moldable and malleable scheduling

The most relevant section of its documentation is:

**[Ranges: MIN-MAX slots](https://github.com/chalkworth/leasehold/blob/main/docs/reference.md?utm_source=chatgpt.com#ranges-min-max-slots)**

It supports requests such as:

```bash
leasehold hold --weight 1-16 -- python script.py
```

Or in Python:

```python
with leasehold.lease((1, 16)) as lease:
    my_job(lease.weight)
```

The scheduler first determines whether the minimum can be satisfied. It then distributes additional available slots according to its allocation policy.

Most importantly, its range documentation explicitly states:

> It does not grow or shrink while the lease is held, unless the lease is elastic.

That is exactly the distinction you were making in your previous message. ([GitHub](https://raw.githubusercontent.com/chalkworth/leasehold/main/docs/reference.md))

It supports both scheduling models:

| Model | Leasehold terminology |
|---|---|
| Rigid scheduling | Fixed-weight lease |
| Moldable scheduling | Range lease |
| Malleable scheduling | Elastic lease |

For your use case, you would want ordinary, non-elastic range leases.

### One configuration detail: headroom

By default, Leasehold intentionally keeps some capacity available for future requests.

On an otherwise idle machine with eight slots, its default policy can grant six slots to a request for 1-8 slots, keeping two available.

This is configurable through the pool's `headroom` setting:

```toml
[pools.work]
headroom = 0
```

You would also need to account for the configured machine ceiling, other pools' reservations, memory limits and fairness policies if you want a strictly greedy allocation. ([GitHub](https://raw.githubusercontent.com/chalkworth/leasehold/main/docs/reference.md))

## 3. Crash recovery and resource ownership

Leasehold uses renewable leases rather than relying exclusively on process termination or CPU utilization.

The default lease lifetime is 15 seconds. The client maintains the reservation through periodic renewals, normally every five seconds. The Python API runs a background renewal thread automatically.

```text
Python application                 Leasehold daemon
       │                                  │
       ├── acquire(1, 16) ───────────────►│
       │◄──────────── granted 12 ─────────┤
       │                                  │
       ├── renew ────────────────────────►│
       │                                  │
       ├── renew ────────────────────────►│
       │                                  │
       X process crashes                  │
                                          │
                                    TTL expires
                                          │
                                    release 12 slots
```

The server also stores lease state in SQLite, allowing a daemon restart without immediately losing all reservation information. ([GitHub](https://raw.githubusercontent.com/chalkworth/leasehold/main/docs/reference.md))

This satisfies much of your crash recovery requirement, although it is not quite as strong as kernel-managed process-lifetime reservations.

For example, if the Python process is suspended with `SIGSTOP` for longer than the lease lifetime, or its renewal thread is prevented from running, its reservation could expire despite the process still existing.

That is a real difference from `SEM_UNDO`, `pidfd` or kernel-managed file locks.

## 4. It also integrates with GNU Make

Leasehold can create a GNU Make-compatible jobserver whose capacity corresponds to the acquired lease.

For example:

```bash
leasehold hold \
    --weight 1-16 \
    --jobserver \
    --no-elastic \
    -- make
```

The resulting architecture is approximately:

```text
             machine-wide leasehold daemon
                         │
              ┌──────────┴──────────┐
              │                     │
          lease A               lease B
          12 slots               4 slots
              │                     │
       GNU Make jobserver     Python application
              │                     │
        ┌─────┴─────┐          4 workers
        │           │
       make       cargo
```

It can also communicate allocated parallelism through environment variables for programs that do not understand the GNU Make protocol.

Its GNU Make integration is particularly interesting for your `gnumake-tokenpool` project. ([PyPI](https://pypi.org/project/leasehold/))

However, the direction of integration matters:

```text
Leasehold → GNU Make jobserver
```

I did not find evidence of the reverse:

```text
Existing GNU Make jobserver → Leasehold client
```

So it is not a universal jobclient in that sense.

## 5. It even partially implements your `runlater` idea

Another interesting discovery in the configuration reference is the existence of a dedicated `lend` resource class.

The configuration supports:

| Setting | Purpose |
|---|---|
| `quiet_s` | Required duration of inactivity |
| `cpu_pressure_max` | Maximum CPU pressure |
| `memory_pressure_max` | Maximum memory pressure |
| `load_per_cpu_max` | Maximum load per CPU |
| `window` | Allowed execution time window |
| `revoke_grace_s` | Grace period before revocation |

The documentation explicitly gives an overnight window as an example. ([GitHub](https://raw.githubusercontent.com/chalkworth/leasehold/main/docs/reference.md))

For your preferred hours, the relevant configuration fragment would be:

```toml
[lend]
window = "22:00-08:00"
quiet_s = 600
```

This is not a complete configuration, and lending would also have to be enabled for an appropriate pool.

Furthermore, lending leases are intentionally preemptible, unlike ordinary work leases. It is not a persistent todo queue like Pueue, but it does implement much of the resource availability policy of your `runlater` project.

## 6. Other newly discovered implementations

I also found several other projects during this search, although none appears as close as Leasehold.

| Project | Interesting functionality | Missing functionality |
|---|---|---|
| [SEAMM Scheduler](https://molssi-seamm.github.io/seamm_scheduler/api/seamm_scheduler.html?utm_source=chatgpt.com) | Python abstraction covering a local CPU and memory scheduler and HPC-style job submission | In-process resource reservation |
| [VUnit Yavs](https://pypi.org/project/vunit-yavs/?utm_source=chatgpt.com) | Token lending, concurrent simulations and recovery of tokens after termination | General-purpose client API |
| [MoleditPy Job Server](https://pypi.org/project/moleditpy-job-server/?utm_source=chatgpt.com) | Durable CPU/RAM reservations, Python client and surviving daemon restarts | Requires job submission |
| [ACME](https://github.com/esi-neuroscience/acme?utm_source=chatgpt.com) | Python parallel execution supporting local and cluster environments | Requires executor-style computation |

SEAMM Scheduler is particularly interesting because it explicitly addresses the problem of several independent computational workflows oversubscribing a single workstation that does not normally have an HPC queueing system installed. ([molssi-seamm.github.io](https://molssi-seamm.github.io/seamm_scheduler/api/seamm_scheduler.html?utm_source=chatgpt.com))

## 7. So does a *universal* jobclient already exist?

I would now distinguish between two meanings of universal.

| Functionality | Existing implementation |
|---|---|
| Universal client usable by arbitrary Python applications | **Leasehold** |
| Arbitrary minimum-maximum CPU reservations | **Leasehold** |
| Automatic discovery of its own machine-wide daemon | **Leasehold** |
| Automatic standalone fallback | **Leasehold** |
| GNU Make-compatible token acquisition | Your `gnumake-tokenpool`, Linux `jobserver.py` |
| Universal HPC job submission | `pysqa`, `executorlib` |
| Universal acquisition across unrelated jobserver protocols | Still not found |

The missing functionality appears to be specifically **backend interoperability**, rather than the resource reservation semantics themselves.

In other words, I found an existing implementation of something very close to:

```python
import leasehold

with leasehold.lease((1, 16)) as lease:
    my_job(lease.weight if lease.held else 16)
```

But I still haven't found an existing implementation of:

```python
import universal_jobclient

with universal_jobclient.acquire((1, 16)) as allocation:
    # Automatically selected backend:
    #   leasehold
    #   GNU Make
    #   Guildmaster
    #   Steve
    #   Slurm
    #   Flux
    #   standalone

    my_job(allocation.cpus)
```

The latter remains hypothetical.

**I would investigate Leasehold before developing anything new.** It is the first project I've found in this investigation that explicitly implements your particular combination of range requests, non-elastic reservations, admission control, automatic daemon discovery and standalone fallback, all through a small synchronous Python API.

Its main disadvantages are its alpha status, its dependence on its own daemon, and the lack of verified interoperability with existing third-party jobservers. I reviewed its documentation but did not install or runtime-test it, and I haven't verified whether it is already packaged in nixpkgs.

---

**Sources:**

- [leasehold · PyPI](https://pypi.org/project/leasehold/)
- [](https://raw.githubusercontent.com/chalkworth/leasehold/main/docs/reference.md)
- [seamm_scheduler package — SEAMM Scheduler documentation](https://molssi-seamm.github.io/seamm_scheduler/api/seamm_scheduler.html?utm_source=chatgpt.com)

## Prompt:
12/20/2026, 11:05:18 AM

nice! leasehold seems to be a really good find, so now i only have to add the nixos module `services.leasehold`

let me expand a bit on my "runlater" idea: basically the idea is to distinguish between jobs with high priority versus low priority.

jobs with high priority should run as soon as possible, also during the day, because these high-priority jobs are blocking my todo-list for this day ("i want to finish this today"). during the day, the jobserver should not use all CPU cores, so i still can use my machine for low-CPU-load "frontend" tasks like web browsing or text editing, so during the day the jobserver's CPU load should be limited somewhere around 80%. only during nights (when i am not using the machine for my "frontend" tasks, when i am "away from keyboard" for 8 hours) the jobserver should use all CPU cores.

jobs with low priority should run only at night and after all high-priority jobs are done, so during the day my CPU is free for new high-priority jobs

optionally, the jobserver should run low-priority jobs also during the day, and when new high-priority jobs are requested, it should kill the running low-priority jobs to free the CPU for the new high-priority jobs

is this logic already implemented in the leasehold "jobserver"?

## Response:
12/20/2026, 11:05:22 AM

> **Searched ⁨raw.githubusercontent.com⁩**
>
> 
>
> Worked for 9s

**Yes, Leasehold already implements most of your `runlater` scheduling logic**, including the optional preemption of low-priority jobs. In fact, its `lend` lease type is specifically intended for this purpose.

I checked the current upstream [Leasehold reference manual](https://github.com/chalkworth/leasehold/blob/main/docs/reference.md), particularly the sections on lending, resource pools, containment and runtime configuration.

The main missing pieces appear to be scheduled changes to the overall CPU capacity, strict separation between running high- and low-priority jobs, and a persistent todo queue with automatic resubmission of interrupted jobs.

## 1. Comparison with your requirements

| Requirement | Leasehold support |
|---|---|
| High-priority jobs can run at any time | ✅ Native |
| Low-priority jobs can run only at night | ✅ Native |
| Configurable overnight window, e.g. 22:00-08:00 | ✅ Native |
| High-priority jobs take precedence over waiting low-priority jobs | ✅ Native |
| Low-priority jobs wait until all high-priority jobs have **finished** | ⚠️ Not strictly |
| Optionally run low-priority jobs during daytime | ✅ Native |
| Automatically terminate low-priority jobs when capacity is needed | ✅ Native |
| Graceful termination followed by forced termination | ✅ Native |
| Wait for machine inactivity before starting low-priority jobs | ✅ Native |
| Limit individual jobs to their allocated CPU capacity | ✅ With containment |
| Limit aggregate CPU capacity to 80% during daytime | ⚠️ Requires configuration |
| Automatically increase capacity to 100% at night | ⚠️ External timer |
| Detect actual keyboard/mouse inactivity | ❌ Not found |
| Persistent todo queue surviving reboots | ❌ Not found |
| Automatically restart preempted jobs | ❌ Not found |
| Suspend and resume low-priority jobs instead of killing them | ❌ Not found for lending |

These distinctions are based on the upstream development documentation, not a runtime test of a particular release. ([GitHub](https://raw.githubusercontent.com/chalkworth/leasehold/main/docs/reference.md))

## 2. Leasehold already distinguishes between high- and low-priority jobs

Leasehold defines five kinds of leases.

| Lease kind | Intended purpose | Preemptible |
|---|---|---|
| `work` | Your own regular work | No |
| `external` | CI runners, external workloads | No |
| `lend` | Opportunistic background computation | **Yes** |
| `maintenance` | Exclusive machine access | No |
| `observed` | Accounting for programs outside Leasehold | No |

For your use case, only `work` and `lend` are necessary. The default scheduling policy gives preference to `work` and serves `lend` last. ([GitHub](https://raw.githubusercontent.com/chalkworth/leasehold/main/docs/reference.md))

Conceptually, you could implement two commands:

```bash
runnow() {
    leasehold hold \
        --kind work \
        --weight "1-$(nproc)" \
        -- "$@"
}

runlater() {
    leasehold hold \
        --kind lend \
        --weight "1-$(nproc)" \
        --if-unavailable fail \
        -- "$@"
}
```

Then use them like this:

```bash
# High priority
runnow python build-search-index.py

# Low priority
runlater python compress-videos.py
runlater python generate-thumbnails.py
runlater python optimize-database.py
```

Note that these shell functions are blocking wrappers, not asynchronous queue submission commands. I would add a persistent queue separately.

Also, `--if-unavailable fail` is particularly important for `runlater`: otherwise Leasehold's default behaviour is to run the command without a lease when the daemon is unavailable, which would defeat your overnight scheduling policy.

## 3. Native overnight scheduling

The most relevant documentation section is [Lending](https://github.com/chalkworth/leasehold/blob/main/docs/reference.md#lending).

Leasehold has a dedicated `[lend]` configuration section.

For example, the following configuration fragment expresses your preferred overnight window:

```toml
[lend]
pools = ["lend"]

window = "22:00-08:00"

quiet_s = 600

cpu_pressure_max = 10
memory_pressure_max = 5
load_per_cpu_max = 0.25

revoke_grace_s = 30
```

The following conditions must be satisfied before lending capacity becomes available:

- The current local time is inside the configured window.
- No non-lending request is waiting for capacity.
- CPU pressure is sufficiently low.
- Memory pressure is sufficiently low.
- The machine has satisfied the inactivity conditions for `quiet_s` seconds.

If these conditions cease to hold, Leasehold revokes the outstanding lending leases. ([GitHub](https://raw.githubusercontent.com/chalkworth/leasehold/main/docs/reference.md))

This means that your desired scheduling policy is already largely implemented.

```text
              08:00                         22:00
                │                             │
                │         DAYTIME             │    NIGHTTIME
                │                             │
work       ──────────────────────────────────────────────────
                │                             │
lend       ─────┘                             └──────────────
                │                             │
                │        prohibited           │    allowed
```

If you want low-priority jobs to become eligible immediately at 22:00, rather than after a ten-minute quiet period, you could reduce `quiet_s`.

### Important distinction: idle CPU versus idle user

Leasehold uses Linux Pressure Stall Information (PSI), with load average as a fallback.

It does not appear to check whether the user is physically present at the computer.

These are different things:

| Situation | User idle | CPU idle |
|---|---|---|
| Reading a long article | No | Yes |
| Watching a video | No | Possibly |
| Sleeping while compiling software | Yes | No |
| Sleeping with no active jobs | Yes | Yes |

For your fixed 22:00-08:00 window, this distinction is probably acceptable.

For a more sophisticated `runlater` implementation, you could additionally integrate desktop inactivity detection through `systemd-logind` or your Wayland compositor.

## 4. Automatic termination of low-priority jobs

This is already implemented, including graceful termination and cleanup.

Suppose you have a machine with 16 CPUs and configure your lending pool to be capable of using all 16.

```text
12:00  Low-priority job receives 16 CPUs.

12:30  High-priority job requests 8 CPUs.

12:30  High-priority request cannot be satisfied.
       Leasehold revokes lending leases.

12:30  Low-priority wrapper receives revocation.
       Sends SIGTERM to its process group.

12:30  Low-priority process exits.

12:30  High-priority job receives its allocation.
```

If the low-priority process does not terminate voluntarily, the `leasehold hold` wrapper escalates to `SIGKILL` after its configured grace period.

Even better, Leasehold provides a dedicated exit code for this situation. ([GitHub](https://raw.githubusercontent.com/chalkworth/leasehold/main/docs/reference.md))

| Exit code | Meaning |
|---:|---|
| `0` | Successful execution |
| `69` | Daemon unavailable, when configured to fail |
| `75` | Timed out waiting for capacity |
| **`76`** | **Lease revoked or lending lease lost** |
| `77` | Request rejected |
| `127` | Command could not be started |

**Exit code 76 is particularly useful for implementing `runlater`.**

Your queue manager can distinguish an interrupted computation from an ordinary application failure, provided the application itself does not use the same exit code.

For example, a very simple retrying wrapper:

```bash
runlater_worker() {
    while true; do
        leasehold hold \
            --kind lend \
            --weight "1-$(nproc)" \
            --if-unavailable fail \
            -- "$@"

        result=$?

        case "$result" in
            0)
                return 0
                ;;
            75|76)
                # Busy or preempted.
                sleep 60
                ;;
            *)
                return "$result"
                ;;
        esac
    done
}
```

This is an illustrative wrapper, not a persistent queue. It also assumes your low-priority jobs are safe to restart.

For expensive computations, I would make the application save intermediate results periodically so preemption doesn't discard hours of work.

## 5. One important difference: waiting versus running high-priority jobs

Your requirement is slightly stricter than Leasehold's existing scheduling policy.

You want:

```python
def allow_low_priority_jobs():
    return (
        is_night()
        and high_priority_jobs_waiting == 0
        and high_priority_jobs_running == 0
    )
```

Leasehold's documented behaviour is closer to:

```python
def allow_low_priority_jobs():
    return (
        is_inside_lending_window()
        and non_lending_jobs_waiting == 0
        and machine_pressure_is_low()
        and quiet_period_elapsed()
        and sufficient_capacity_available()
    )
```

In other words, **Leasehold permits low-priority jobs to coexist with running high-priority jobs**, as long as sufficient capacity remains available and the other lending conditions hold.

Consider a 16-core machine:

| Running high-priority jobs | Waiting high-priority jobs | Free CPUs | Your strict policy | Leasehold lending |
|---:|---:|---:|---|---|
| 0 | 0 | 16 | Allowed | Allowed |
| 1 using 4 CPUs | 0 | 12 | Prohibited | Potentially allowed |
| 1 using 8 CPUs | 0 | 8 | Prohibited | Potentially allowed |
| 1 using 16 CPUs | 0 | 0 | Prohibited | Cannot fit |
| 1 using 16 CPUs | 1 | 0 | Prohibited | Revoked |

Similarly, if a new high-priority request can be satisfied without terminating existing lending jobs, the request itself does not necessarily trigger preemption. ([GitHub](https://raw.githubusercontent.com/chalkworth/leasehold/main/docs/reference.md))

This matters particularly for your moldable jobs requesting `1-16` CPUs.

Suppose a lending job holds 15 CPUs and your new high-priority job requests 1-16 CPUs. If the remaining CPU satisfies its minimum, it could start with just one CPU rather than evicting the lending job and obtaining all 16.

That is probably the most significant semantic mismatch with your intended priority policy.

I would consider proposing an upstream configuration option along the lines of:

```toml
[lend]
# Hypothetical new options
require_empty_pools = ["work"]
revoke_on_request = ["work"]
```

These are proposed options, not currently documented Leasehold settings.

## 6. Automatically switching between 80% and 100% CPU capacity

Here, Leasehold already provides an important building block that should make your NixOS module relatively straightforward.

**You can change a pool's maximum capacity at runtime**, without restarting the daemon.

For example, on a machine with 16 logical CPUs:

```bash
# Daytime: 13/16 CPUs = 81.25%
leasehold pool set work --max 13
```

```bash
# Nighttime: 16/16 CPUs = 100%
leasehold pool set work --max 16
```

Or restore its configured maximum:

```bash
leasehold pool set work --reset
```

Runtime overrides last until the daemon restarts. ([GitHub](https://raw.githubusercontent.com/chalkworth/leasehold/main/docs/reference.md))

I did not find a native recurring schedule for these pool limits, but systemd timers can provide that functionality.

### Proposed NixOS integration

Assuming your module provides `services.leasehold.package` and creates `leasehold.service`, the following is an illustrative implementation:

```nix
{ config, pkgs, ... }:

let
  leasehold = "${config.services.leasehold.package}/bin/leasehold";

  cpus = 16;
  dayCpus = builtins.div (cpus * 80 + 50) 100;
in
{
  systemd.services.leasehold-schedule = {
    description = "Apply day/night Leasehold scheduling policy";

    after = [ "leasehold.service" ];
    requires = [ "leasehold.service" ];
    wantedBy = [ "leasehold.service" ];

    serviceConfig.Type = "oneshot";

    script = ''
      hour=$((10#$(${pkgs.coreutils}/bin/date +%H)))

      if (( hour >= 8 && hour < 22 )); then
        ${leasehold} pool set work --max ${toString dayCpus}
      else
        ${leasehold} pool set work --max ${toString cpus}
      fi
    '';
  };

  systemd.timers.leasehold-schedule = {
    wantedBy = [ "timers.target" ];

    timerConfig = {
      OnCalendar = [
        "*-*-* 08:00:00"
        "*-*-* 22:00:00"
      ];

      Persistent = true;
      AccuracySec = "1s";
    };
  };
}
```

I deliberately used one service that determines the current time, rather than two services that blindly apply their respective policies. This makes reconciliation after missed timers easier.

The module is hypothetical and untested. In particular, you would need to ensure daemon readiness, reapply overrides after daemon restarts, and explicitly configure the lending pool's capacity and reservations. The example only changes the `work` pool, not aggregate machine capacity across multiple pools.

### An even more important consideration: existing allocations

Suppose a high-priority job starts at 07:55 and receives 16 CPUs.

At 08:00, you lower the pool maximum to 13.

A non-elastic lease remains allocated at its original size. The lower limit affects admission of subsequent jobs rather than forcibly shrinking that existing allocation.

This is consistent with your earlier requirement that the jobserver should keep its promise to the jobclient.

However, if you want to enforce an immediate 80% daytime CPU-time ceiling even for jobs that started during the night, you need an additional mechanism.

## 7. Use a parent systemd slice for the actual CPU-time ceiling

For your specific workstation use case, I would combine Leasehold's admission control with a separate systemd slice containing all scheduled computation.

```text
system.slice
user.slice
    │
    ├── Desktop applications
    │   ├── Firefox
    │   ├── Text editor
    │   └── Terminal
    │
    └── computation.slice
        ├── work.slice
        │   ├── High-priority job A
        │   └── High-priority job B
        │
        └── lend.slice
            ├── Low-priority job C
            └── Low-priority job D
```

Conceptually, the aggregate CPU quota would change according to the time of day.

For a 16-core machine:

| Time | Capacity | systemd CPUQuota |
|---|---:|---:|
| 08:00-22:00 | 80% | `1280%` |
| 22:00-08:00 | 100% | `1600%` or unlimited |

For example, assuming a corresponding system-level slice containing all computational workloads:

```bash
# Daytime
systemctl set-property --runtime \
    computation.slice CPUQuota=1280%
```

```bash
# Nighttime
systemctl set-property --runtime \
    computation.slice CPUQuota=1600%
```

The actual slice hierarchy must be arranged accordingly; changing the daemon's own slice does not automatically move independently launched client processes into it.

Leasehold itself also supports:

```toml
[contain]
mode = "auto"
hard_cpu = true
```

This enables CPU quota enforcement for individual contained commands, rather than merely assigning relative CPU weights. ([GitHub](https://raw.githubusercontent.com/chalkworth/leasehold/main/docs/reference.md))

I would distinguish between the two mechanisms:

| Mechanism | Responsibility |
|---|---|
| Leasehold CPU slots | Decide which jobs may start |
| Leasehold hard CPU containment | Prevent individual jobs exceeding their allocations |
| Parent systemd CPU quota | Enforce aggregate daytime CPU-time consumption |
| systemd CPU weight | Prefer interactive applications during contention |
| systemd timers | Switch policies between day and night |

This also allows your jobserver to maintain its slot reservations while temporarily throttling their aggregate execution. It does mean that a reserved slot no longer guarantees a full core's worth of CPU time during the transition.

## 8. Preventing lending jobs from triggering their own termination

There is another interesting configuration detail in the upstream documentation.

By default, Leasehold examines the pressure of the whole machine, including the low-priority jobs themselves.

Consequently, a sufficiently CPU-intensive lending job could create enough pressure to trigger its own revocation.

The upstream developers have explicitly considered this problem. Their recommended approach is to put lending jobs in a separate `lend.slice` and configure `pressure_cgroups` to monitor the other workload slices instead. ([GitHub](https://raw.githubusercontent.com/chalkworth/leasehold/main/docs/reference.md))

This is particularly important if your ultimate goal is to achieve 100% CPU utilization at night.

Otherwise, you could theoretically end up with:

```text
22:00  Machine idle
22:10  Start lending job
22:11  CPU pressure exceeds threshold
22:11  Kill lending job
22:21  Machine idle again
22:21  Restart lending job
22:22  CPU pressure exceeds threshold
...
```

I would make the appropriate systemd slice configuration part of your `services.leasehold` NixOS module rather than leaving this to individual applications.

## 9. What remains of your `runlater` project?

I would implement `runlater` as a relatively thin layer on top of Leasehold.

```text
                   runnow        runlater
                      │              │
                      │       persistent queue
                      │              │
                      │        queue worker
                      │              │
                      ▼              ▼
                 kind=work       kind=lend
                      │              │
                      └──────┬───────┘
                             │
                      Leasehold daemon
                             │
                 ┌───────────┴───────────┐
                 │                       │
           admission control       preemption
                 │                       │
                 └───────────┬───────────┘
                             │
                      systemd cgroups
                             │
                          hardware
```

Your own implementation would primarily be responsible for persistent command storage, execution history, retrying preempted jobs and optionally enforcing strict priority ordering.

You could expose the whole thing declaratively through NixOS:

```nix
{
  services.leasehold = {
    enable = true;

    scheduling = {
      day = {
        start = "08:00";
        cpuPercent = 80;
      };

      night = {
        start = "22:00";
        cpuPercent = 100;
      };
    };

    lending = {
      enable = true;
      onlyAtNight = true;
      requireWorkQueueEmpty = true;
      preemptOnWorkRequest = true;
      quietSeconds = 600;
    };
  };

  services.runlater = {
    enable = true;
    retryPreemptedJobs = true;
  };
}
```

These are proposed NixOS module options, not existing upstream options.

**My conclusion is that you probably don't need to implement another jobserver.** Leasehold already implements the difficult parts of your low-priority scheduling model, particularly renewable reservations, time-window eligibility, resource-pressure detection, revocation and process-group termination.

The two features I would most seriously consider contributing directly upstream are **time-dependent resource pool limits** and **strict lending exclusion while higher-priority jobs are running or requested**.

Everything else could reasonably remain in your NixOS module and a small independent `runlater` queue manager.

---

**Sources:**

- [](https://raw.githubusercontent.com/chalkworth/leasehold/main/docs/reference.md)



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)