<h1 align="center">gitplots</h1>

<p align="center"><b>Windows · PowerShell · Homelab · Local-first tools · Check-before-you-run security</b></p>

<p align="center">
  <a href="https://github.com/gitplots/HaltLaunch"><img src="https://img.shields.io/badge/HaltLaunch-checks%20it%20before%20you%20run%20it-0b1b2b?style=for-the-badge&logo=powershell&logoColor=2ec4b6" alt="HaltLaunch" /></a>
  <a href="https://github.com/gitplots/LocalProof"><img src="https://img.shields.io/badge/LocalProof-private%20grammar%20checker-0b1b2b?style=for-the-badge&logo=electron&logoColor=ffb703" alt="LocalProof" /></a>
</p>

<p align="center">
  I keep infrastructure running by day. Off the clock I build small tools that run on your own machine,<br/>
  don't phone home, and check things before you trust them.
</p>

<br/>

## Tools you can run today

<table>
  <tr>
    <td valign="top" width="55%">
      <h3><a href="https://github.com/gitplots/HaltLaunch">HaltLaunch</a></h3>
      <b>Checks it before you run it.</b> Point it at a GitHub repo, an installer, a Python package or an AI model file, and it tells you in plain words whether something looks wrong. It also checks how locked down your PC is.
      <br/><br/>
      Read-only by default: anything that changes your PC asks you first and says what you give up. A desktop app on Windows, a terminal menu on Linux and macOS.
      <br/><br/>
      <a href="https://github.com/gitplots/HaltLaunch"><img src="https://img.shields.io/github/stars/gitplots/HaltLaunch?style=for-the-badge&logo=github&label=Star%20it&color=2ec4b6&labelColor=0b1b2b" alt="Star HaltLaunch on GitHub" /></a>
    </td>
    <td valign="top" width="45%">
      <b>Get it</b> (Windows PowerShell). The first line only downloads the installer so you can read it first:
      <br/><br/>
      <code>irm https://raw.githubusercontent.com/gitplots/HaltLaunch/main/install.ps1 -OutFile install.ps1</code>
      <br/><br/>
      <code>powershell -ExecutionPolicy RemoteSigned -File .\install.ps1</code>
      <br/><br/>
      Or download the ZIP from <a href="https://github.com/gitplots/HaltLaunch/releases/latest">Releases</a>.
    </td>
  </tr>
  <tr>
    <td valign="top" width="55%">
      <h3><a href="https://github.com/gitplots/LocalProof">LocalProof</a></h3>
      <b>A grammar checker that keeps your writing private.</b> Instant spelling and grammar checks, plus optional local AI rewrites through Ollama. Nothing you write leaves your PC.
      <br/><br/>
      Press <code>Ctrl + Alt + G</code> in almost any app to check the text you selected.
      <br/><br/>
      <a href="https://github.com/gitplots/LocalProof"><img src="https://img.shields.io/github/stars/gitplots/LocalProof?style=for-the-badge&logo=github&label=Star%20it&color=ffb703&labelColor=0b1b2b" alt="Star LocalProof on GitHub" /></a>
    </td>
    <td valign="top" width="45%">
      <b>Get it</b> (Windows 10 and 11):
      <br/><br/>
      Download <code>LocalProof-Setup</code> from <a href="https://github.com/gitplots/LocalProof/releases/latest">Releases</a> and run it. Each release lists its SHA-256 so you can check the download first.
    </td>
  </tr>
</table>

## How I build

- **Local first.** Your files, text and results stay on your computer. No accounts, no telemetry.
- **Ask before changing anything.** Tools read by default and say what a change gives up before making it.
- **Read before you run.** Every install step can be read first, including mine.
- **Free to use.** Source-available under the Functional Source License (FSL-1.1-ALv2): use it, change it and share it at home or at work, but don't resell it. Each release becomes Apache 2.0 after two years.

## Built with

<p>
  <img src="https://img.shields.io/badge/PowerShell-0b1b2b?style=flat-square&logo=powershell&logoColor=2ec4b6" alt="PowerShell" />
  <img src="https://img.shields.io/badge/Python-0b1b2b?style=flat-square&logo=python&logoColor=2ec4b6" alt="Python" />
  <img src="https://img.shields.io/badge/JavaScript-0b1b2b?style=flat-square&logo=javascript&logoColor=2ec4b6" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Electron-0b1b2b?style=flat-square&logo=electron&logoColor=2ec4b6" alt="Electron" />
  <img src="https://img.shields.io/badge/Docker-0b1b2b?style=flat-square&logo=docker&logoColor=2ec4b6" alt="Docker" />
  <img src="https://img.shields.io/badge/Bash-0b1b2b?style=flat-square&logo=gnubash&logoColor=2ec4b6" alt="Bash" />
  <img src="https://img.shields.io/badge/Ollama-0b1b2b?style=flat-square&logo=ollama&logoColor=2ec4b6" alt="Ollama" />
</p>

## Get in touch

| You want to... | Do this |
|---|---|
| Report a bug or suggest an idea | Open an issue in that project |
| Report a security problem | The project's **Security** tab, then **Report a vulnerability** (please not a public issue) |
| Support the work | The **Sponsor** button, coming soon |

<p align="center"><sub>gitplots · local-first tools · checks before trust</sub></p>
