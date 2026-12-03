<img src="banner/banner.svg" alt="FindYourFeathers, procedures, the public copy: a road of six numbered stops in sage, lit one at a time." width="100%">

# <img src="assets/icons/scroll-text.svg" width="32" height="32" alt=""> FindYourFeathers · procedures, the public copy

![Kind](https://img.shields.io/badge/Kind-public_copy-4f8a63?style=flat-square)
![Edits](https://img.shields.io/badge/Pages-arrive_by_sync_only-1f3b2c?style=flat-square)
![Changed](https://img.shields.io/badge/Changed-2026--12--03-3f6e51?style=flat-square)
![For](https://img.shields.io/badge/For-visitors-64748b?style=flat-square)

A **procedure** says how an approved thing is done, step by step, so a person or their helper can do it without the
author in the room. This repository holds only the procedures an owner has chosen to show visitors, copied here by a
machine from the private procedures. Nobody edits it by hand.

## <img src="assets/icons/workflow.svg" width="24" height="24" alt=""> How the pages get here

```mermaid
flowchart LR
  H["FindYourFeathers/ops-standard-operating-procedures<br/>(private: every procedure, drafts and all)"] -->|"only the paths in PUBLIC-ALLOWLIST.txt,<br/>after a tripwire that reads every file"| P["this repository<br/>(public)"]
```

- <img src="assets/icons/filter.svg" width="16" height="16" alt=""> **Allowlist, not exclude list.** A procedure is private until an owner lists it. Forgetting to list one leaves it
  private: the safe failure.
- <img src="assets/icons/scan-search.svg" width="16" height="16" alt=""> **Every file is read before it leaves.** Text, the words inside every PDF, the text inside office files; anything a
  machine cannot read waits until a person has opened it and said so. Keys, agent notes and legal folders never leave.
- <img src="assets/icons/circle-dashed.svg" width="16" height="16" alt=""> **Nothing has arrived yet** if this page is the only one here. Nothing is listed, and nothing is waiting on anyone.

## <img src="assets/icons/footprints.svg" width="24" height="24" alt=""> What will arrive, and how

**What.** Only procedures an owner chooses. The private list holds three examples, ready and switched off: *How a change travels* (SOP-OPS-001), with its PDF once one exists, *Tripwires, firewalls and shields* (SOP-IT-004), and the icons those pages draw. They are about how a home on GitHub is kept.

**How.**

1. An owner removes the `#` in front of a line in the private list, `PUBLIC-ALLOWLIST.txt`, by pull request. A helper never does.
2. An owner gives the copy its key, once (`sh scripts/setup-lane-keys.sh` in the private repository).
3. On the next change there, a machine reads every listed file and copies it here. If a file cannot be read, or holds something that should not leave, nothing is copied.
4. Each page arrives under its own folder: `OPS/`, `IT/`, `GOV/`, `COM/`, with `assets/icons/` beside them and PDFs under `pdf/`.
5. Putting the `#` back takes the page away again at the next copy.

## <img src="assets/icons/scroll-text.svg" width="24" height="24" alt=""> What this repository holds

| This repository holds | Written by |
| --- | --- |
| this `README.md`, `banner/`, `LICENSE`, `LICENSE-CONTENT` | the first commit; the automatic copy never touches them |
| every other file (the procedures, their PDFs, `assets/icons/`) | the automatic copy only; never edited here |

<img src="assets/icons/footprints.svg" width="16" height="16" alt=""> Once they are here, start with **SOP-COM-001** (*New to GitHub: your first hour*) and **SOP-OPS-001** (*How a change
travels*). The organisation's front door is its profile: [github.com/FindYourFeathers](https://github.com/FindYourFeathers).

<sub>FindYourFeathers on GitHub · code MIT, words CC BY-SA 4.0 (`LICENSE`, `LICENSE-CONTENT`). Icons: Lucide (ISC), see <code>assets/icons/LICENSE</code>. Kept by the drasticstatic lab.</sub>
