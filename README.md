<p align="center">
  <img src="docs/icon.png" width="96" alt="Socialite icon">
</p>

<h1 align="center">Socialite</h1>

<p align="center">
  Your chats and social networks in one window, with a separate profile for each side of your life.
</p>

<p align="center">
  <a href="https://github.com/Amariless/Socialite-Releases/releases/download/v1.5.0/Socialite-Setup-1.5.0.exe"><img src="https://img.shields.io/badge/Windows-Installer_.exe-17161c?style=for-the-badge&labelColor=6c5ce7&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0wIDMuNCA5LjggMnY5LjRIMHpNMTEgMS44IDI0IDB2MTEuM0gxMXpNMCAxMi42aDkuOFYyMkwwIDIwLjZ6TTExIDEyLjZoMTNWMjRsLTEzLTEuOHoiLz48L3N2Zz4=" alt="Download for Windows"></a>
  <a href="https://github.com/Amariless/Socialite-Releases/releases/download/v1.5.0/Socialite-1.5.0-linux-x86_64.AppImage"><img src="https://img.shields.io/badge/Linux-AppImage-17161c?style=for-the-badge&labelColor=6c5ce7&logo=linux&logoColor=white" alt="Download for Linux"></a>
</p>

<p align="center">
  <img src="docs/screenshot.png" width="880" alt="Socialite showing WhatsApp inside a Personal profile">
</p>

## What it is

Socialite puts WhatsApp, Telegram, Discord, Instagram, Slack and everything else in one desktop app, each one in its own tab in the sidebar. No more twenty browser tabs, no more getting logged out.

<table>
  <tr>
    <td width="55%"><img src="docs/profiles.png" alt="Three Socialite profiles: Personal, Work and Gaming"></td>
    <td width="45%">
      <h3>A profile for everything</h3>
      <p>Make as many profiles as you need, like Personal, Work or Gaming, each with its own icon, color and set of apps.</p>
      <p>Profiles don't share anything, not even logins, so you can have your personal and your work WhatsApp open at the same time.</p>
    </td>
  </tr>
  <tr>
    <td width="55%">
      <h3>Add any website</h3>
      <p>More than 35 services are ready to add in one click: messaging, social networks, email, video, music and work tools.</p>
      <p>Missing one? Give it a name and its web address and it becomes one more tab, with its own icon and notifications.</p>
    </td>
    <td width="45%"><img src="docs/custom-site.png" alt="Adding a custom website in Socialite"></td>
  </tr>
</table>

## Features

- **Stay logged in.** Close the app, open it again and you're still in, like a native app.
- **Notifications from your system**, with on/off switches for each profile and each service, and a *Do not disturb* schedule.
- **Unread counts** in the sidebar and on the app icon.
- **Search everything** with <kbd>Ctrl</kbd>+<kbd>K</kbd>: networks, tabs, bookmarks, history, settings and the web.
- **A built-in browser** with tabs, private tabs, bookmarks, history and downloads, separate for each profile.
- **Six languages.** <img src="https://flagcdn.com/20x15/es.png" width="20" height="15" alt=""> Español · <img src="https://flagcdn.com/20x15/gb.png" width="20" height="15" alt=""> English · <img src="https://flagcdn.com/20x15/br.png" width="20" height="15" alt=""> Português · <img src="https://flagcdn.com/20x15/fr.png" width="20" height="15" alt=""> Français · <img src="https://flagcdn.com/20x15/de.png" width="20" height="15" alt=""> Deutsch · <img src="https://flagcdn.com/20x15/it.png" width="20" height="15" alt=""> Italiano. It follows your system language, or you can pick one in *Settings → General*.
- **Dark mode for every site**, even the ones that don't have one.
- **Light on memory.** Services you don't use stay asleep until you open them, and browser tabs you haven't looked at go to sleep and come back where you left them. The ones you need notifications from can stay always on.
- **Make it yours**: collapsible groups in the sidebar, custom CSS for each service, your own keyboard shortcuts and an always-on-top window.
- **See what each one costs**: memory and processor use for every service and tab.
- **A daily backup** of your setup, keeping the last seven.
- **Built-in tracker blocking**, plus the extensions you already use in Chrome, Brave, Edge or Firefox (an ad blocker, for example).
- **Take your setup to another computer** by exporting and importing it.
- Lives in the system tray and can start with your computer.

## Limitations

- **Gmail and Google sign-in don't work.** Google deliberately blocks signing in from apps that embed websites, like Socialite. That's why Gmail isn't in the list, and signing in to other sites with your Google account may fail too. There's no reliable fix for this yet.
- The unread count comes from each page's title. Services that only change their icon won't show a number, although their notifications still arrive.

## Download

| System | Download | Notes |
|---|---|---|
| **Windows** | [Installer (.exe)](https://github.com/Amariless/Socialite-Releases/releases/download/v1.5.0/Socialite-Setup-1.5.0.exe) | Windows 10 or 11. |
| **Linux** | [AppImage](https://github.com/Amariless/Socialite-Releases/releases/download/v1.5.0/Socialite-1.5.0-linux-x86_64.AppImage) | Any distribution. Make it executable (`chmod +x`) and open it. |
| **Arch, CachyOS, Manjaro** | [Package (.pacman)](https://github.com/Amariless/Socialite-Releases/releases/download/v1.5.0/Socialite-1.5.0-linux-x64.pacman) | Install it with `sudo pacman -U` followed by the file name. |
| **Debian, Ubuntu, Mint** | [Package (.deb)](https://github.com/Amariless/Socialite-Releases/releases/download/v1.5.0/Socialite-1.5.0-linux-amd64.deb) | Double-click it or install it with `sudo apt install ./` followed by the file name. |

There's no macOS version yet. Older versions and release notes are on the [Releases](https://github.com/Amariless/Socialite-Releases/releases) page.

When a new version is out, Socialite tells you when you open it and updates from this repository. You can also check in *Settings → About*, or run `socialite --update` in a terminal on Linux. The `.pacman` and `.deb` packages ask for your password to install.

If you installed version 1.0.0 or older from the `.pacman` package, download the new one and install it once by hand: those versions can't update themselves.

## Feedback

Found a bug, have an idea or just want to say something? Each button opens a short form.

<p>
  <a href="https://github.com/Amariless/Socialite-Releases/issues/new?template=bug.yml"><img src="https://img.shields.io/badge/Report_a_bug-6c5ce7?style=for-the-badge" alt="Report a bug"></a>
  <a href="https://github.com/Amariless/Socialite-Releases/issues/new?template=idea.yml"><img src="https://img.shields.io/badge/Suggest_an_idea-6c5ce7?style=for-the-badge" alt="Suggest an idea"></a>
  <a href="https://github.com/Amariless/Socialite-Releases/issues/new?template=comment.yml"><img src="https://img.shields.io/badge/Leave_a_comment-6c5ce7?style=for-the-badge" alt="Leave a comment"></a>
</p>

---

<sub>This repository only hosts the installers; the source code is private.</sub>
