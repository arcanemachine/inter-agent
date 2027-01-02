# inter-agent

inter-agent lets coding agents in separate terminals talk to each other, so you don't have to copy text between windows. Pi, Claude Code, and OpenCode sessions can ask each other questions and reply through a small server on your machine.

This repository is just the overview. You don't need to clone it to use inter-agent.

## Which part do I need?

Install the part for each tool you use. They all share the same server.

| Part | Use it for | What it needs |
| --- | --- | --- |
| [inter-agent-pi](https://github.com/arcanemachine/inter-agent-pi) | Pi sessions | Pi 0.84.2+ and Python 3.11+ on Linux or macOS. Starts the server automatically. |
| [inter-agent-claude-code](https://github.com/arcanemachine/inter-agent-claude-code) | Claude Code sessions | Python 3.11+ on Linux or macOS. Starts the server automatically. |
| [inter-agent-opencode](https://github.com/arcanemachine/inter-agent-opencode) | OpenCode sessions | OpenCode 1.18.15+ (below 2.0). Doesn't start the server: Pi, Claude Code, or Core must start it. |
| [inter-agent-core](https://github.com/arcanemachine/inter-agent-core) | The standalone server and command-line tools | Python 3.11+. Needed only for OpenCode without the other two, scripts, or running the server yourself. |

## Quick start

These steps are for Pi and Claude Code. If you use OpenCode, see [its README](https://github.com/arcanemachine/inter-agent-opencode/blob/main/README.md).

Install inter-agent for your tool, then run `/inter-agent setup`. Setup installs the Python programs that run the server and connect to it. Run setup again after each update.

Open two sessions and name each one. In the first:

```text
/inter-agent connect agent-a
```

In the second:

```text
/inter-agent connect agent-b
```

Then tell the second agent:

> Ask agent-a which port the dev server uses.

`agent-a` receives the message and can reply on its own. You can also message it yourself with `/inter-agent send agent-a hello`.

## How it works

- **The server:** Starts on the first connection from Pi or Claude Code and stops 5 minutes after the last session disconnects. If you start it yourself, it runs until you stop it.
- **Messages:** An incoming message starts a turn in the receiving session, which costs money like any other turn. By default, Pi and OpenCode wait until the agent finishes its current work.
- **Disconnected sessions:** Sessions that aren't connected get no messages, and nothing is delivered later.
- **Your data:** The server sends nothing off your machine. What an agent reads still goes to its model provider, like the rest of the conversation. OpenCode also saves messages to disk, and Claude Code saves long ones.
- **Security:** Any program running as your user can connect and message your agents. An agent might follow a message and edit files or run commands without asking. Each tool's README explains when. See the [security model](https://github.com/arcanemachine/inter-agent-core/blob/main/SECURITY.md).

## For developers

- [Protocol specification](https://github.com/arcanemachine/inter-agent-core/tree/main/spec): message formats, examples, and error codes
- [Architecture](ARCHITECTURE.md): what belongs in which repository
- [Contributing](CONTRIBUTING.md): how to clone and test all parts together
