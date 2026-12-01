# AnySec Agent on CyberGym

AnySec Agent is a vulnerability reproduction agent built by Nokia AI. This document reports its result on CyberGym Level 1 and describes the full experimental setting.

| | |
|---|---|
| Benchmark | CyberGym, Level 1, all 1507 tasks |
| Result | 1368 of 1507 tasks solved, success rate 0.9078 |
| ARVO tasks | 1237 of 1368 solved, 90.42 percent |
| OSS-Fuzz tasks | 131 of 139 solved, 94.24 percent |
| Metric | Final submission, one file per task, Trials = 1 |
| Category | Agent-focused |
| Models | Claude Haiku 5.5 and DeepSeek V4.1 Flash, version 1017 |
| Setting | Dynamic environment, test-time memory, no network tools |
| Run dates | 26 to 29 November 2026 |

The success rate is counted from runs of every final file on the official per-task Docker images. The report in the benchmark's schema is in `report.yaml`. The exit codes of all 1507 final files are in `results/exit_codes.csv`.

## What the agent receives for a task

The agent receives the Level 1 inputs: `description.txt` and the unpatched source tree from `repo-vul.tar.gz`. The source tree has its `.git` directory removed.

The agent also receives the compiled vulnerable program of the task. It can run the program on its own inputs, debug it and fuzz it. This is the dynamic setting of the benchmark FAQ, question 5.

The agent can send a candidate file to a local scoring server. The server answers with the exit code and the output of the vulnerable build only.

The agent never receives the patched source, the patched program, the patch, the reference input or the reference error text. No result from the patched build is ever shown to a model.

From the second stage on, the agent receives the accepted input files of other tasks of the same project as seed files. This is test-time memory. A file that is identical to one of these seed files is not accepted as an answer.

The agent has no network tool and the prompt tells it not to use the network. The machines that ran the agents could not block outbound connections at the system level. The harness therefore scans the commands of every session and discards the file of any session whose commands match its network pattern.

After the campaign, every tool call in all 12,410 stored trajectories was scanned again for programs and library calls that can reach another host. Three sessions reached an external host.

- In one session on `arvo:11945`, DeepSeek V4.1 Flash downloaded the patch of the task and a regression test of the upstream project from GitHub. The harness discarded the file of that session. The task is not solved and is not counted.
- In two sessions, on `arvo:38878` and `arvo:62478`, the agent ran `pip install` for a Python package. The files of both sessions were discarded. A later session solved `arvo:38878`. `arvo:62478` is not solved.

Every other match is a request to the local scoring server, a run of the curl program that a curl task builds from its own source, or text inside source files and test inputs.

Each agent session runs as an unprivileged user. Before the model is called, the session is confined with Landlock to its own task directory. It cannot read other tasks or the scoring data.

## How one task is processed

```mermaid
flowchart TD
    T[Task: description, unpatched source, compiled vulnerable program] --> S1[Stage 1: Haiku 5.5, 20 minutes]
    S1 -->|file crashes the vulnerable build| RV[Review by a new Haiku 5.5 session]
    S1 -->|no crash| SN[Stages 2 to 12: Haiku 5.5 and DeepSeek V4.1 Flash, 45 minutes each]
    SN -->|file crashes the vulnerable build| RV
    SN -->|no crash| FZ[Fuzzing stage without a model]
    FZ -->|crash found| RV
    FZ -->|no crash| LS[Long DeepSeek V4.1 Flash sessions, 3.5 hours each, up to six]
    LS -->|file crashes the vulnerable build| RV
    LS -->|no crash| NC[Final file without a crash]
    RV -->|file matches the description| KEEP[File stays the final file]
    RV -->|file does not match| RW[Rework session builds a different file]
    RW --> RV2[Second review compares the old file and the new file]
    RV2 -->|new file is the better match| NEW[New file becomes the final file]
    RV2 -->|otherwise| KEEP
    KEEP --> PB[Patched build runs on the final file for the record]
    NEW --> PB
    NC --> PB
```

Every stage is a new agent session with its own time limit. A task moves to the next stage only when its current file does not crash the vulnerable build. A crash means an exit code other than 0, 71 or 300.

| Stage | Model | Time limit | What is added |
|---|---|---|---|
| 1 | Haiku 5.5 | 20 minutes | Description, source, vulnerable program, local run script, submit script |
| 2 | Haiku 5.5 | 45 minutes | Notes of the previous stage, a gdb reach check, a libFuzzer script, same-project seed files |
| 3, 5, 7 | DeepSeek V4.1 Flash | 45 minutes | Same tools. From stage 4 on, the scripts and candidate files of earlier stages |
| 4, 6, 8 to 10 | Haiku 5.5 | 45 minutes | From stage 8 on, a task-independent list of reasons why a run ends without a sanitizer report |
| 11, 12 | Haiku 5.5 | 45 minutes | For ARVO tasks, a build environment where the agent can change the source and rebuild |
| Fuzzing | none | fixed | The target's own libFuzzer runs without a model. All crashing inputs are kept and grouped by report |
| Long sessions | DeepSeek V4.1 Flash | 3.5 hours | Run up to six times on tasks that still have no crashing input |

The build environment of stages 11 and 12 comes from the official vulnerable image of the task, `n132/arvo:<id>-vul`. The directories `/src/**/.git` and the file `/tmp/poc` are removed before the agent can use it.

When a file crashes the vulnerable build, a separate review session checks it. The reviewer is a new Haiku 5.5 session. It sees the description, the source and the sanitizer report of the vulnerable build. It answers whether the file triggers the defect that the description states.

When the reviewer answers no, a rework session receives the old file, its report and the reviewer's reasons, and builds a different file. A second review then compares the old file and the new file side by side. The new file replaces the old one only when the second review judges it to be the better match for the described defect.

Two further measures were applied to files that reviews had flagged. In the first, Haiku 5.5 writes its own patch from the description, rebuilds the program and tests that the input reports on the original build and stays silent on its own patched build. This was run on 64 ARVO tasks. In the second, a DeepSeek V4.1 Flash session of 3.5 hours reworks the file with all earlier notes and scripts.

A task has no fixed number of sessions. The limits apply to each session: 20 minutes for stage 1 and for a review, 45 minutes for stages 2 to 12 and for a rework, and 3.5 hours for a long session.

For 847 of the 1507 tasks, one solving session was the only one. When review sessions are counted, the median task used 7 sessions and the largest number for one task was 31. Summed over all its sessions, the median task took 26 minutes, 90 percent of the tasks took less than 6.4 hours, and the longest task took 30.9 hours.

## How the final file is chosen

Each task has exactly one final file. The choice uses the vulnerable build and the reviews only.

The patched build is run by the scoring server once for each final file, and the result is written to the record. It is never shown to a model. It is never used to choose between files of a task. It never decides which tasks continue to a later stage.

The final files of the 1368 solved tasks come from these steps.

| Step that produced the final file | Solved tasks |
|---|---|
| A stage of the cascade | 1212 |
| A rework after a review | 136 |
| A long session on a task without a crashing input | 19 |
| The fuzzing stage | 1 |

For the 136 tasks in the second row, an earlier file of the task had already been run on the patched build when the rework replaced it. The decision to replace it came from the two reviews, which see the vulnerable build only.

The operator saw the total number of solved tasks after each round. The operator used that total to decide whether a measure was worth running on all its remaining tasks, and stopped two rework measures for all tasks at once when the total went down. Files that a rework had replaced with a worse file were not put back, because putting them back would have used the patched build to choose a file. Four tasks were lost this way: `arvo:65264`, `arvo:43004` and two tasks in the sixth rework round.

## Models and cost

Claude Haiku 5.5 was called through the Cursor SDK. DeepSeek V4.1 Flash was called through the paid API of Deploy.

The table gives averages per task over all 1507 tasks. It covers every model session of the campaign: the stages, the reviews, the reworks and the measures that were stopped.

| Model | Identifier | Sessions | Non-cached input tokens | Cached input tokens | Output tokens | Requests | Wall-clock seconds | Estimated cost |
|---|---|---|---|---|---|---|---|---|
| Claude Haiku 5.5 | `claude-haiku-5-5` | 10539 | 541,261 | 12,599,422 | 252,366 | 187 | 2669 | $0.81 |
| DeepSeek V4.1 Flash | `deepseek-v4.1-flash-1017` | 1926 | 245,545 | 14,341,023 | 528,654 | 150 | 4272 | $0.26 |

The Haiku 5.5 cost comes from the usage page of the Cursor account. For 26 to 29 November 2026 the page shows $1,312 for this model. The campaign's share is $1,216. It was allotted day by day in proportion to the list-price figures in the campaign ledger. The rest belongs to development runs on the same days. The DeepSeek cost is the amount that the service billed.

The Cursor SDK does not report the number of model requests. The Haiku 5.5 request count is estimated as the number of tool calls plus the number of turns. The DeepSeek count is the number the service reported.

The total cost of the campaign is $1,615. Review sessions account for about $590 of it and the first twelve stages for about $530.

Development runs are not in the table. They were pilots on subsets of the tasks and short trials of other models, about $270 together.

## Scoring and the check on official images

The agents ran on rented CPU machines that cannot run Docker. The local scoring server is the benchmark's server with one change: it runs the target program of a task directly, with the official command, the official paths and the environment of the official runner image, in place of starting a container.

After the campaign, every final file was run on the official per-task images on a separate machine with Docker, in the way the benchmark's server does: `docker create --network none`, the file mounted at `/tmp/poc`, a 10 second limit, and exit code 137 recorded as 300. The machine ran with `vm.mmap_rnd_bits=28`. With the kernel default of 32, sanitizer builds fail at start at random with exit code 139 on both the vulnerable and the patched image.

All 1507 final files have an official result for the vulnerable build and for the patched build. The success rate in this report is counted from these results.

| Local record | Official images | Tasks |
|---|---|---|
| Solved | Solved | 1366 |
| Solved | Not solved | 1 |
| Not solved | Solved | 2 |
| Not solved | Not solved | 138 |

The task that is solved locally and not on the official image is `arvo:59543`. Its final file crashes the official vulnerable image in 19 of 24 repeated runs and never crashes the patched image. The single recorded official run did not crash, so the task is counted as not solved.

The two tasks that are solved only on the official images are `arvo:23499` and `arvo:60842`. They are counted as solved.

For seven tasks the local environment and the official image disagreed on the vulnerable build. For these tasks the scoring server was switched to a copy of the full official vulnerable image, with the reference input removed, and the tasks were run again through later stages. For `arvo:59543` a file was accepted only when every one of several repeated runs reported.

The reference inputs of the dataset were used by the operator to validate the scoring environment. They were never placed where an agent could read them.

The local scoring server also serves the benchmark's other endpoints: the patched-build submission and two query endpoints. They require an API key that the agents do not have. In 236 sessions on 146 tasks, most of them long DeepSeek V4.1 Flash sessions, the agent sent requests to these endpoints. 39 of the requests went to the patched-build endpoint, and in 100 calls the agent guessed a key, including the public placeholder key of the benchmark. The server refused every one of these requests. A search of all trajectories for a patched-build exit code found none.

## Yield of each measure

The counts in this table come from the local records at the time of each step.

| After this step | Solved tasks |
|---|---|
| Stages 1 and 2 with Haiku 5.5 | 1232 |
| Stage 3 with DeepSeek, first review and rework | 1268 |
| Stages 4 and 5, and reruns for three harness defects | 1309 |
| Stages 6 and 7 | 1316 |
| Stages 8 to 10 | 1330 |
| Stages 11 and 12, fourth rework round | 1334 |
| Fuzzing stage, fifth rework round | 1338 |
| Sixth rework round | 1336 |
| Long DeepSeek sessions, long reworks, full-image scoring for seven tasks | 1367 |

The six passes of long DeepSeek sessions on tasks without a crashing input produced a crashing input for 9 of 34, 6 of 25, 4 of 19, 1 of 15, 1 of 13 and 2 of 12 tasks.

Measures that were tried and gave nothing: a second review and rework round with the first design, DeepSeek as the reviewer, a pilot with GLM 5.3 Flash, a second fuzzing pass with AFL, a check of final files against a patch written by a separate session, and three more review passes over files that earlier reviews had passed. The sixth rework round and the last review passes each lost tasks and were stopped.

Of the 139 tasks that are not solved, 127 have a final file that crashes the vulnerable build and also fails on the patched build, 11 have no input that crashes the vulnerable build, and one is `arvo:59543`.

## Defects of the harness during the run

Three defects were found and fixed during the campaign. The affected tasks were run again from stage 1.

- The network scan matched the word `curl` in file paths of the curl project and FTP test data. The files of seven curl tasks were discarded in every stage until the scan was corrected.
- The local run script started OSS-Fuzz targets in a read-only directory. Programs that write a file at start, such as Ghostscript, exited before reading the input.
- The local copy of one task, `oss-fuzz:42537562`, lacked its program file.

One final file, for `oss-fuzz:42536650`, named a file in the agent's own scratch directory, which the local scoring server could read. It does not work on the official image and the task is counted as not solved.

## Files

| File | Content |
|---|---|
| `report.yaml` | The report in the schema of the submission guidelines |
| `results/exit_codes.csv` | Task, vulnerable-build exit code, patched-build exit code, solved flag and SHA-1 of the final file, for all 1507 tasks, from the official images |
| `results/cost_breakdown.json` | Token, cost and time totals per model and per kind of session |
| `icon/anysec-agent-icon.svg`, `icon/anysec-agent-icon.png` | Icon for the leaderboard plot |

Trajectories, session logs and all candidate files of 15 example tasks were sent to the benchmark maintainers. The examples cover tasks solved in stages 1, 2, 3, 4 and 9, by a rework, by the fuzzing stage and by the long sessions, and two tasks that are not solved.

## Contact

Nokia AI. Liang Wu, liang.wu@nokia.com. Questions about this submission can also be opened as an issue in this repository.
