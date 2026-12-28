# RelayDAG

[![Linux and macOS checks](https://github.com/duskvein1/RelayDAG/actions/workflows/relaydag.yml/badge.svg)](https://github.com/duskvein1/RelayDAG/actions/workflows/relaydag.yml)

RelayDAG runs a graph of local commands on Linux or macOS. Give it a JSON workflow and a budget for parallel work. It starts tasks when their dependencies finish, prioritizes the longest estimated path, and saves progress so you can resume an interrupted run.

[Download the latest release](https://github.com/duskvein1/RelayDAG/releases/latest) · [Example workflow](example.json) · [MIT license](LICENSE)

## Run your first workflow

Download and extract the archive for your machine. Use `linux` or `darwin` (macOS) for the operating system, and `amd64` (Intel/AMD) or `arm64` (Apple silicon or ARM Linux) for the processor. Each archive includes the executable and a three-task workflow that uses standard system commands.

From the extracted directory:

```sh
# Preview the schedule without executing commands.
./relaydag -plan quickstart.json

# Execute the tasks and save successful results.
./relaydag -state demo.state quickstart.json

# Resume using the same checkpoint.
./relaydag -state demo.state quickstart.json
```

The first execution prints the operating system and CPU architecture. The report task waits for both checks to finish. Running it again with the same checkpoint prints:

```text
checkpoint: 3/3 tasks already complete
```

To build from source with Go 1.22 or newer:

```sh
git clone https://github.com/duskvein1/RelayDAG.git
cd RelayDAG
go build -o relaydag .
./relaydag -plan examples/quickstart.json
```

## How scheduling works

The repository's own four-task workflow has three slots. The unit tests reserve two, so static analysis can use the third. The build waits for both checks, and the smoke test runs the resulting executable.

```mermaid
flowchart LR
    A["unit · 2 slots"] --> C["binary · 2 slots"]
    B["vet · 1 slot"] --> C
    C --> D["smoke · 1 slot"]
```

| Plan field | Meaning |
| --- | --- |
| `capacity` | Total slots available to the workflow. |
| `id`, `command` | Unique task name and an argument array. The first element is the executable. |
| `needs` | IDs that must succeed before this task starts. |
| `slots` | Capacity reserved until the command exits. |
| `cost` | Relative runtime estimate used to prioritize ready work. |
| `timeout_seconds` | Optional time limit for a command and its process group. |

RelayDAG rejects cycles and missing dependencies before launching commands. It scores each task by adding its cost to the highest score among its children. When the highest-ranked ready task needs more slots than are free, a smaller ready task can use that capacity. One coordinator owns the scheduling state. Workers return outcomes through a channel.

## Failure and recovery

A failed task blocks its descendants. Independent branches can finish, and running the same plan again retries the unfinished work. After each success RelayDAG flushes a temporary checkpoint, renames it atomically, and syncs its directory before releasing dependent tasks. An advisory lock prevents two runners from sharing a checkpoint at the same time.

**A command can run twice** if the process stops after an external side effect and before its success reaches disk. Design writes to be idempotent or deduplicate them in the receiving system. The checkpoint tracks the plan and working directory. Use a fresh checkpoint after changing input files, source code or environment variables. Run workflows you trust, since commands inherit your user permissions.

## Verify the runner

With Go and a C compiler available, run the repository's own pipeline from the checkout:

```sh
go vet ./...
go test -race -count=10 ./...
go run . -state build.state example.json
```

The tests exercise cycle detection, critical-path ordering, capacity backfilling, failure isolation, checkpoint recovery and lock contention.

## للعرض في مقابلة

شغّل المثال مرتين بنفس ملف الحالة. في المرة الأولى تظهر نتائج المهام الثلاث، وفي الثانية يتخطّاها المجدول لأن نجاحها محفوظ. والسؤال الأهم للنقاش هو ما يحدث إذا نفّذت مهمة أثرًا خارجيًا ثم انقطع البرنامج قبل حفظ نجاحها. هنا تقدر تشرح لماذا صمّمت المهمة بحيث يكون تكرارها آمنًا.

للتوسعة، أضف بصمة لملفات الإدخال واختبارًا يثبت أن تغيير ملف واحد يعيد تشغيل المهمة المتأثرة والمهام المعتمدة عليها فقط.
