# Godot Master Initialization Prompt

Turn a rough request for a Godot game into a structured master prompt an AI coding agent can follow. Use this template when you want the agent to understand the project, define what success looks like, and verify its work before reporting back.

[Read the master initialization prompt](./For%20Godot%20Engine%20%E2%80%93%20Master%20Initialization%20Prompt%20for%20Game%20Source%20Code%20Design.txt)

## How to use it

1. Open a chat with an AI coding assistant. Attach the TXT file or paste its contents into the chat.
2. Replace `[ENTER TASK HERE]` under `MAIN TASK` with a concrete request. Include the relevant scenes or systems, target platforms, constraints, and acceptance criteria. Share the Godot version and scripting language if they are known.
3. Ask the assistant to generate the task-specific master prompt. It should have four sections: `ROLE`, `CONTEXT`, `RULES`, and `EXECUTION LOOP`.
4. Review the generated prompt and give it to the agent working in your project. The template asks that agent to carry applicable rules into the project's existing `AGENTS.md` while preserving existing instructions.

For example, replace the placeholder with:

```text
Add a pause menu to my Godot game for desktop and Android.
Use the existing pause scene and input actions.

Acceptance criteria
- Pause stops gameplay while the menu remains interactive.
- Resume returns control to the player without resetting the scene.
- The Android Back action opens and closes the menu.
- Run the existing tests and check the menu in a playtest.
```

## What the template covers

- **Godot project discovery.** Read the repository instructions and identify the engine version, renderer, languages, target platforms, and build tools. Trace scenes, resources, signals, and autoloads before editing.
- **Implementation and debugging.** Preserve scene references, save data, and existing interfaces. Use logs and profiling to diagnose problems, then verify the fix with a regression test.
- **Verification.** Run headless tests and playtest the game. For Android work, the included workflow uses debug builds, BlueStacks, and ADB logs.
- **Licensing.** Check the provenance of third-party code and fonts and retain the required notices.
- **Agent roles and build reuse.** The template suggests roles for implementation, tests, and build verification. It also describes how compatible C++ tests can reuse an executable while running in separate processes.

Before using the template, adapt its named AI models, Android emulator setup, build milestones, and Git rules to your project and the tools you have available.

Created by Marcin Matysek (rewertynPL). Released under the [MIT License](./LICENSE).
