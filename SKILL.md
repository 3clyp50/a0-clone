---
name: a0-clone
description: Clone Agent Zero containers on your computer or a VPS. Choose which settings and data to copy.
triggers:
  - clone my instance
  - duplicate this container
  - copy my Agent Zero instance
  - clone my VPS instance
  - clone into a worktree
---

# a0-clone

For a Launcher-managed local instance, point users to **Launcher → Instances → select the source → Clone → Workspace copy**. For a how-to question, explain the relevant selection. When asked to make the clone, carry it through using the Launcher or an available Docker connection that can honor the request.

## Identify the source and destination

Use the supplied URL, container name, Docker context, SSH host, folder and conversation history. If the destination host is unspecified, use the source host when that fits the request. Match the source to a container ID on the intended engine. A URL may lead through a reverse proxy or SSH tunnel. Ask only for a missing detail that changes which container, destination, or access path to use.

Use an authorized Docker context, SSH session, or the connected A0 CLI host (`host-code-execution`) where it reaches that engine. A Web UI login grants application access only. If host access is missing, name the specific connection or permission needed. Resolve `localhost` from the machine making the connection and bind paths on the destination Docker host. A clone that must reflect edits in a laptop worktree needs access to that live folder. A one-time transfer to a VPS gives it a separate copy.

## Choose what travels

Honor the scope the user already gave. If it is open, ask **“What should the clone start with?”** and offer these choices.

| Choice | What the clone gets |
|---|---|
| Fresh data, same installed runtime | Same application and required runtime changes, with a new, empty data location. |
| Settings and model credentials only | Application preferences, model presets and provider credentials. Chats, projects, schedules, messaging sessions and unrelated secrets stay with the source. |
| All persistent data | Independent copies of the workspace and persistent stores, including chats, projects, credentials, schedules and integrations. Identify active jobs or bots before first boot so the user can choose whether both instances should run them. |

In the Launcher, **Clear** starts with an empty workspace and **Select all** copies all of `/a0/usr`. All categories are selected initially. Submitting **Clone** starts the new instance after copying. **Secrets and API keys** includes `secrets.env` and OAuth account state. Check that the source image, environment, mounts and category selections match the chosen scope. Use the manual route for a narrower credential selection, installed changes outside the image, a specific worktree, or state that needs a consistent restore or adjustments before first boot.

## Make and verify the copy

For a manual clone, read [the Docker procedure](references/docker.md). Create a separate name, endpoint and writable storage. Preserve the source's availability and access controls. Verify the destination UI or service, the requested data scope, and any folder mapping. Report the reachable address (or SSH forward for a VPS), container name, host-to-container mapping, what was copied, and anything that still needs a login or could not be verified.
