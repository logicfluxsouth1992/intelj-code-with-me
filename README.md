<h1 align="center">Intelj Code With Me - Real-Time Collaborative Coding Environment for Windows 10/11</h1>

<p align="center"><i>Intelj Code With Me is a collaborative development session tool that lets multiple people edit the same project inside a JetBrains IDE at once. It is built for remote pair programming, distributed code reviews, and mentored onboarding, where talking about code is not as good as typing in it together.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ea580c?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Intelj Code With Me on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://logicfluxsouth1992.github.io/intelj-code-with-me/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Intelj Code With Me

Intelj Code With Me is a real-time collaboration plugin and session service for JetBrains IDEs, published by JetBrains. Unlike screen sharing or plain video calls, it gives every participant a live cursor inside the actual editor, so guests can navigate files, follow the host's view, and make edits with their own keyboard rather than watching someone else type. The host keeps control over what guests may do, from read-only observation to full editing, and can revoke access at any moment.

It was built for the everyday situation where a developer needs a second pair of eyes on a Windows machine: a colleague in another office, a teammate on a different OS, a student learning a codebase, or an interviewer watching a candidate solve a problem. On Windows 10 and 11 it sits quietly inside the IDE you already use, so there is no separate application to launch, no project to re-upload, and no copy of the code that drifts out of sync with the repository you have open.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit, version 1809 or later) | Windows 11 (64-bit, current release) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more for large projects |
| GPU or network | 5 Mbps stable connection | 15 Mbps or more, wired or strong Wi-Fi |
| Storage | 500 MB free for IDE and plugin | 2 GB free plus space for project indexes |
| IDE | Any current JetBrains IDE with the plugin installed | Same IDE version on host and guest machines |

## What It Does

* Opens a shared editing session where every guest sees the host's project tree and open files in real time.
* Places a colored cursor and selection highlight for each participant directly in the editor.
* Lets guests follow the host's navigation so their view scrolls and switches files automatically.
* Carries voice and video calls inside the session window so conversation and code stay in one place.
* Sends an invitation link that a guest opens to join, with no project files transferred manually.
* Applies per-guest permissions for editing, terminal use, and running or debugging code.
* Shows who is connected and what each person is changing while the session is active.

## Why It's Useful

The clearest case is a bug that only reproduces on one machine. Instead of describing the stack trace over chat and waiting for screenshots, you start a session, your colleague follows your cursor into the failing function, and you fix it together in a few minutes. The code never leaves the open project, and there is no question about whether the other person is looking at the same revision.

For teams spread across time zones or offices, it removes the friction of pairing through a shared screen. Screen sharing at high resolution is heavy on bandwidth and leaves the guest unable to scroll, click, or type. A Code With Me session sends only editor state, which stays usable on an ordinary home connection and lets the guest actually contribute instead of narrating instructions.

It also lowers the risk of pasting proprietary code into an external editor or a public playground just to review it with someone. Because the session runs against the project already open in the IDE, the usual tooling, breakpoints, and version control history are all still there, and the host can end the session and cut access at any time.

## Getting Started

1. Install a current JetBrains IDE on your Windows machine, then open Settings > Plugins, search for Code With Me, and install it from the Marketplace.
2. Restart the IDE, open the project you want to share, and click the Code With Me icon or select Tools > Code With Me to start a session.
3. Choose the access level for guests, either read-only for a review or full editing for pairing, and set a session name so invitees know what they are joining.
4. Copy the invitation link and send it to your guest, who opens it in a browser and joins through the JetBrains client or their own IDE.
5. Confirm the session works by asking the guest to click a file and watching their cursor appear in your editor.

## Common Tasks

**Start a pairing session with a colleague.** Open Tools > Code With Me, pick Full editing access, and click Start Session. Copy the link that appears and send it over chat, and your colleague joins in a browser without installing anything.

**Review a pull request together.** Open the branch locally, start a read-only session, and walk the guest through the diff while they follow your scrolling. Switch individual guests to editing only if you want them to leave inline fixes.

**Bring a new team member up to speed.** Share the main project in follow mode so the newcomer's editor tracks your navigation file by file. Turn on the voice call so you can explain the architecture while they watch where you click.

**Hand over a debugging session.** Start a session with terminal access enabled, let the guest run the failing test in your project, and watch the output arrive in the same run window. End the session when the fix is confirmed.

## FAQ

### Can a guest join without installing a JetBrains IDE?

Yes. Invited guests can join through a lightweight JetBrains client in the browser, which gives them the editor view and collaboration features without a full IDE install. Installing the same IDE on their side unlocks the complete toolset.

### Can I limit what a guest is allowed to change?

Each participant has an access level, ranging from read-only viewing to full editing, terminal access, and permission to run or debug code. You can change a person's level during the session and remove them entirely if needed.

### Does the session work if my teammate uses macOS or Linux?

Yes. The host runs the project on Windows, and guests can join from any supported operating system because the session sends editor state rather than requiring matching machines. IDE plugin versions should be reasonably close for the best experience.

### What happens to my code when the session ends?

Nothing is uploaded or stored on a server. Edits made during the session are applied to the project on the host's machine, and once the session closes, guest access stops immediately and the invitation link no longer works.

## Notes

Intelj Code With Me is a product of JetBrains, and JetBrains, IntelliJ, and related IDE names are trademarks of their respective owner. This page is an independent description of the tool and is not affiliated with or endorsed by JetBrains.