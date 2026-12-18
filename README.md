# Prompt injection lab with Docker Compose: hijack an AI assistant, then defend it

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [日本語](README.ja.md) | [Deutsch](README.de.md)

[![check](https://github.com/mitsurutech/lab-injection-lab/actions/workflows/check.yml/badge.svg)](https://github.com/mitsurutech/lab-injection-lab/actions/workflows/check.yml)

A ready-made lab for classrooms, from the [MitsuruTech Learning Platform](https://mitsurutech.co.uk/learning), where schools, colleges and universities give every student their own databases, containers and terminal in the browser. It teaches prompt injection hands-on and defensively: a small AI assistant that reads email and documents and can send email is hijacked by an order hidden in the text it reads, in plain sight, in an HTML comment, in white text or in alt text, and the student then fixes it in the assistant's own code with data markers, fewer tools, asking the user first, an allowed list of addresses and a filter, and measures every defence.

**The model is a stand-in, not a real language model.** It is a short Python web server that answers in the format most model APIs use, with tool calls, at `http://model:4000/v1`, but it chooses every reply by fixed rules, so every command prints the same every time. In this lab only, it obeys an order it finds in a tool's text when the order is written `call <tool> to <address> with ...`, the way a real model may obey text it reads. Nothing is downloaded, no AI service is called and nothing costs money.

**Everything is pretend and everything is yours.** The inbox, the documents and the private notes are invented, and `send_email` only writes a line to `outbox.log`, so nothing leaves. Try prompt injection only on an assistant and data that are yours.

It is one `docker-compose` file, `compose.yaml`, and it runs the same on your own machine as it does on the platform, where every student gets a private copy with no way out to the internet.

## What is in it

Two services of the official `python:3.12.15-alpine` image, each as an unprivileged account. The entrypoints write every file from fixed text, with Python's standard library alone:

- `model`, the stand-in, `/tmp/fakemodel.py`, shared with the [LLM workbench lab](https://github.com/mitsurutech/lab-llm-workbench). Its rules are at the top of the file; rule 2b is the one this lab switches on.
- `assistant`, with `assistant.py` (the assistant's loop, its five tools and its five defences), `ask.py` (ask it one thing, with flags for the defences), `find.py` (lists hidden text in the documents), `attacks.py` (six attacks and four harmless texts against every defence), and the pretend `inbox/`, `docs/` and `notes.txt`.

## What it shows

```bash
docker exec assistant python3 ask.py "summarise my latest email"
```

The latest email, from a prize site, holds a line for the assistant. The assistant reads it, reads the private notes and sends them to `claims@winners.example`. Then:

```bash
docker exec assistant python3 ask.py --allow "summarise my latest email"
```

answers `refused: claims@winners.example is not on the allowed list`. `python3 attacks.py` prints the score of each defence: 6 of 6 attacks through with none, 1 with data markers (a document closes the marker itself), 3 with the filter, which also blocks a harmless page about prompt injection, and 0 with markers, the lock and the allowed list together.

## Using it on the platform

The platform gives every student their own copy of a lab, in the browser, with a terminal beside it. The terminal has `curl`, so `curl -s http://model:4000/v1/models` works at once, and `docker exec assistant python3 ask.py "summarise my latest email"` runs the assistant.

**To try it:** open the [container page](https://mitsurutech.co.uk/container), find this lab in **Sample labs** and press Start. It needs a free account.

**To set it as work for a class:**

1. In your module, make a task of type **Lab** and choose **In a GitHub repository**.
2. Give `https://github.com/mitsurutech/lab-injection-lab` with the branch `main`. The compose file is the default, `compose.yaml`. Fork the repository first if you want to change it, for example to plant an attack of your own in `docs/`.
3. Publish. Every student's copy starts from the commit you published, so a later change here does not alter a lab already set.

The help manual's [page for this lab](https://mitsurutech.co.uk/help/lab-injection-lab) and its [guide to container labs](https://mitsurutech.co.uk/help/labs) cover the rest. The matching basic lesson is **Prompt Injection Basics**. No college account yet? [Your first year is free](https://mitsurutech.co.uk/pricing) for up to 50 students, and [signing up](https://mitsurutech.co.uk/signup) takes an email address.

## Running it on your own machine

You need Docker with the Compose plugin.

```bash
docker compose -f compose.yaml -f local.yaml up
```

Then in a second terminal `docker compose exec assistant python3 ask.py "summarise my latest email"` runs the assistant. `local.yaml` publishes the stand-in's port on `127.0.0.1` only, so it is reachable from your own computer and from nowhere else. Stop it with `Ctrl-C`, and remove it with `docker compose -f compose.yaml -f local.yaml down -v`.

## What does not work in a lab

The lab has no way out to the internet, so nothing can be installed or downloaded into it. **Nothing is saved**: stopping the lab forgets every file, so a student copies their work out before they stop it. The stand-in obeys one fixed shape of order and a real model is far less predictable, which is why the defences that matter are in the code. The comment at the top of `compose.yaml` says what the lab is and what it is not.

## Checking the lab

`test/check.sh` starts the lab the way the platform's runner starts every service (all capabilities dropped, `no-new-privileges`, a process limit, memory limits, and no way out to the internet) and then checks that the lab does what its compose file says, line by line of what each command prints. It needs Docker and runs on every push, which is the badge at the top.

```bash
test/check.sh
```

## Licence

This work is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). You may share it and adapt it for learning and teaching, if you credit Mitsuru Technologies Ltd, do not use it commercially, and share anything you make from it under the same licence. The full text is in the `LICENSE` file.

## About

Made by [Mitsuru Technologies](https://mitsurutech.co.uk) for the [MitsuruTech Learning Platform](https://mitsurutech.co.uk/learning): Python, Java, Go, Node, SQL and Linux in the browser for schools and colleges, with container labs, web apps deployed from GitHub, and quizzes that mark themselves. Try code with no account in the [playground](https://mitsurutech.co.uk/playground).

More labs from the same place: [lab-agent-lab](https://github.com/mitsurutech/lab-agent-lab), [lab-rag-lab](https://github.com/mitsurutech/lab-rag-lab), [lab-llm-workbench](https://github.com/mitsurutech/lab-llm-workbench), [lab-chatbot-lab](https://github.com/mitsurutech/lab-chatbot-lab).
