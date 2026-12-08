# a0-clone

Give a new worktree its own Agent Zero instance, try a plugin with your usual model settings, or copy a workspace to a VPS. Tell Agent Zero which instance to copy and where you want it to run.

For a quick local copy, open **Instances** in the Agent Zero Launcher, select your instance and click **Clone**. Expand **Workspace copy** to choose what to bring along. The Launcher selects everything by default.

## What to copy

- **Start fresh.** Keep the installed runtime and give the clone an empty workspace.
- **Keep settings and model credentials.** Bring your preferences, model presets and provider credentials. Leave chats, projects and schedules on the original.
- **Copy all persistent data.** Bring chats, projects, schedules and integrations into separate storage. If you have bots or scheduled jobs, decide which instance should run them before starting the copy.

## Install

1. [Download the skill ZIP](https://github.com/3clyp50/a0-clone/archive/refs/heads/main.zip).
2. Open **Import Skills** in Agent Zero and select the ZIP.
3. Enter `a0-clone` as the namespace, check the preview and click **Import**.

## Try it

> Clone this instance into my current worktree. Keep my settings and model credentials.

> Copy the Agent Zero container from my VPS to this laptop. Bring the whole workspace and leave scheduled jobs paused on the laptop.

For a VPS, the agent needs an authorized SSH session or Docker connection to the host. A worktree mount uses a folder on the machine running the new container.
