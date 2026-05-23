# BuckAI HPC Practicum

A 1-credit, self-guided, asynchronous practicum that takes graduate students from "I have a Unity HPC account" to "I can run reproducible Slurm jobs and analyze the results," over the course of one semester.

Built at the [BuckAI Observatory](https://buckai-observatory.org) at Ohio State University.

## What this is

Most grad students in the natural sciences eventually need to run code on a shared compute cluster — but the journey from "I have an account" to "I can submit a reproducible, right-sized job that uses cluster resources responsibly" is rarely covered in any class. **This practicum fills that gap.**

Over 15 weeks, you'll work through **12 hands-on labs plus a 3-week capstone project**, building up from your first SSH connection to a complete reproducible research repo running on OSU's Unity HPC cluster (or OSC).

Each lab takes roughly **one hour of focused work** and produces a verifiable artifact (a config file, a Slurm job log, a `seff` efficiency report, an `environment.yml`, etc.).

## Live site

📖 **Rendered course site:** *coming soon at* `https://buckai-observatory.github.io/buckai-hpc-course/`

📚 **Companion reference handbook:** <http://buckai-observatory.org/buckai-hpc-handbook/>

The handbook covers the underlying material (SSH config, mamba, tmux, Slurm) in textbook style; this course adds structured labs on top.

## Structure at a glance

| Weeks | Module | Labs |
|---|---|---|
| 1–4   | **Connection & environment** | SSH config + multiplexing · VS Code Remote-SSH + AI coding assistant (Claude / Copilot / Gemini) · `.bashrc` foundations · tmux + `livenode` |
| 5–7   | **Python environments & notebooks** | mamba install + project env · the pip-conda trap · Jupyter via OnDemand vs SSH tunnel |
| 8–12  | **Slurm: submitting jobs** | First batch job · **right-sizing (the headline lab)** · measuring memory + diagnostic wrapper · job arrays · GPU jobs or hyperparameter sweep |
| 13–15 | **Capstone** | A real reproducible repo from your own research |

## Audience and prerequisites

- **Primary audience:** grad students in Earth Sciences and related departments in OSU's College of Arts and Sciences.
- **Welcome:** postdocs, advanced undergrads, anyone else at OSU who wants to learn HPC the practical way.
- **Prerequisites:** comfort with Python and a Unix-style terminal. **No** prior HPC, cluster, or Linux-sysadmin experience required.
- **Platform:** primary target is OSU's [Unity HPC cluster](https://asctech.osu.edu/) at ASC, with optional tracks on OSC (Pitzer, Cardinal, Owens).

## How the site is built

This is a [Quarto](https://quarto.org) website. To preview locally:

```bash
git clone https://github.com/buckai-observatory/buckai-hpc-course.git
cd buckai-hpc-course
quarto preview                  # serves at http://localhost:nnnn
```

To render the static site to `docs/`:

```bash
quarto render
```

Source files are `.qmd` (Quarto markdown). Lab content lives in `labs/`, the capstone guide in `capstone/`, the syllabus at the root.

## Course content licensing and contributions

This practicum is **open educational content** — designed to be reused, forked, and adapted by other instructors and institutions. We welcome:

- 🐛 Bug reports and corrections (open an issue)
- 📝 Pull requests with clearer explanations, additional examples, or new labs
- 🍴 Forks for adapting to other clusters (OSC users, other universities — go for it)
- 💡 Suggestions for the capstone project list

If you teach a version of this at your own institution, drop us a note — we'd love to know.

## Acknowledgments

- The Unity HPC team at OSU's ASC for keeping the cluster running.
- Anthropic (Claude), Microsoft/GitHub (Copilot), and Google (Gemini) for AI coding assistants that make this kind of self-guided technical learning much more accessible than it was even two years ago.
- Generations of grad students whose "wait, how do I even submit a job?" questions made it obvious this content was missing.
