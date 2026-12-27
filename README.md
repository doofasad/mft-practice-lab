# MFT Practice Lab

An interactive practice lab for three managed file transfer stacks:

- **IBM Connect:Direct** — process language, PNODE/SNODE, COPY and SYSOPTS, RUN TASK and conditionals, the transfer queue, failure diagnosis.
- **IBM Sterling B2B Integrator** — BPML business processes, services and process data, FTP delivery, maps and EDI flows, fault handling.
- **Progress MOVEit** — Transfer sessions and folder permissions, failure codes, Automation tasks and scheduling.

16 chapters, 41 checked exercises. The exercises are not quizzes: you write a real Connect:Direct process or a real BPML business process and it is parsed and executed against a simulated node, or you work a simulated console or admin panel whose state is checked afterwards. Progress is saved in your browser; there is no account and no server.

## What is real and what is not

Statement syntax, parameters, condition codes, TCQ status codes, command syntax, BPML structure, service and participant names, folder permission behaviour, FTP reply codes and scheduling behaviour follow the vendors' documentation (IBM Connect:Direct 6.5, IBM Sterling B2B Integrator, Progress MOVEit). IBM and Progress message IDs are not reproduced. Screens, colours and wording are this lab's own.

## Sources

- Connect:Direct Process Language Reference Guide 6.5 — https://public.dhe.ibm.com/software/commerce/doc/mft/cdcommon/CDProcessesLanguageRefGuide.pdf
- Connect:Direct for UNIX User Guide — https://public.dhe.ibm.com/commerce/doc/mft/cdunix/41/CDU_UserGuide.pdf
- Connect:Direct status codes — https://www.ibm.com/docs/en/connect-direct/6.3.0?topic=guide-status-codes
- Sterling B2B Integrator: BPML — https://public.dhe.ibm.com/software/commerce/doc/sb2bi/v5r2/SI52_BPML_book.pdf
- Sterling B2B Integrator: Services and Adapters (A–L, M–Z) — https://public.dhe.ibm.com/software/commerce/doc/sb2bi/v5r2/
- MOVEit Transfer folder access — https://docs.progress.com/bundle/moveit-transfer-regularuser-help/page/Folder-Access-Settings.html
- MOVEit Automation schedules — https://www.progress.com/moveit-automation/documentation/tasks/task-elements/task-schedule/how-schedules-work

## Build

The published site is a single static HTML file (`index.html`) built with React and Vite from `src/`. No backend, no runtime dependencies, progress in `localStorage`.
