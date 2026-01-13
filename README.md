# Rsync Glass ✨

_A beautiful, beginner-friendly rsync command generator_

Rsync Glass is a lightweight, single-page web app that helps you safely generate **correct, optimized `rsync` commands** — without memorizing flags or worrying about syntax mistakes.

It’s designed to feel **approachable**, **modern**, and **fast**, even if you don’t live in the terminal every day.

---

## 🌟 Why Rsync Glass?

`rsync` is incredibly powerful… and incredibly easy to get wrong.

Common mistakes include:

- Missing the `:` in remote paths
- Copying the wrong folder level
- Forgetting progress flags
- Accidentally syncing the entire directory instead of its contents

Rsync Glass removes that friction by guiding you step-by-step and generating a **copy-ready command you can trust**.

---

## 🧊 Features

- **Glassmorphism UI** (modern frosted-glass design)
- **Beginner-friendly guidance** for every input
- Generates safe, optimized `rsync` commands
- LAN-optimized defaults (`--whole-file`)
- Progress display support (`-P`)
- Fully client-side (no backend, no data sent anywhere)
- Works offline
- Single HTML file

---

## 🚀 Live Usage

1. Open the app in your browser
2. Enter:
   - Local source folder
   - Remote destination folder
   - Server IP or hostname
   - Remote username
3. Click **Generate Command**
4. Copy → paste → run in your terminal

That’s it.

---

## 🧪 Example Output

```bash
rsync -avP --whole-file /home/user/Videos/ username@192.168.XXX.XXX:/home/user/media/
```

---

## 🖥️ Installation

No installation required.

### Option 1: Download & Run Locally

```bash
git clone
cd rsync_glass
open file.html
```

### Option 2: Host Anywhere

You can host this file on:

- GitHub Pages
- Any static web server
- A NAS or home server
- Your local machine

---

## 🔐 Privacy & Security

- No analytics
- No tracking
- No network requests
- No stored data

Everything runs **entirely in your browser**.

---

## 🧠 Who Is This For?

- Linux & macOS users
- Home lab builders
- NAS owners
- Content creators moving large folders
- Anyone tired of re-Googling rsync syntax

If you’ve ever thought _“I know rsync is great, but I hate typing it”_ — this is for you.

---

## 🛣️ Roadmap

Planned enhancements:

- Copy-to-clipboard button
- SSH port & key options
- Local vs remote toggle
- Trailing-slash warnings
- Light/Dark theme toggle

Suggestions and PRs welcome.

---

## 🤝 Contributing

Pull requests are welcome!

If you have ideas for:

- UX improvements
- Additional rsync flags
- Accessibility enhancements
- Packaging options

Open an issue or submit a PR.

---

## 📄 License

MIT License  
Use it, modify it, share it.

---

## 🙌 Acknowledgements

Inspired by:

- The power of `rsync`
- The frustration of command-line mistakes
- Modern glassmorphism UI trends
