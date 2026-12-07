# Udemie: Udemy, Coursera and LinkedIn Learning course downloader for Windows and Linux

[Udemie](https://www.udemie.study/?utm_source=github&utm_medium=readme&utm_campaign=udemie-releases) is a desktop app that downloads the online courses you already have access to and plays them offline. It works with **Udemy** (including Udemy Business), **Coursera** and **LinkedIn Learning**.

![The Udemie library on the desktop](https://www.udemie.study/images/first-light/v2/udemie-home.webp)

**[Download Udemie for Windows or Linux](https://www.udemie.study/downloads?utm_source=github&utm_medium=readme&utm_campaign=udemie-releases)**

## What it does

- **Udemy course downloader:** save the lessons of the Udemy courses you're enrolled in, with subtitles and course resources (PDFs, code files). [More about Udemy](https://www.udemie.study/platforms/udemy?utm_source=github&utm_medium=readme&utm_campaign=udemie-releases)
- **Coursera downloader:** save the videos, subtitles, transcripts and readings of the Coursera courses you're enrolled in. [More about Coursera](https://www.udemie.study/platforms/coursera?utm_source=github&utm_medium=readme&utm_campaign=udemie-releases)
- **LinkedIn Learning downloader:** save the courses available on your LinkedIn Learning account. [More about LinkedIn Learning](https://www.udemie.study/platforms/linkedin-learning?utm_source=github&utm_medium=readme&utm_campaign=udemie-releases)
- **Watch offline** in the built-in player, search your lessons, take notes and review.
- **Udemie Capture**, a companion Chrome extension, sends the course page you're on to the app in one click. [About the extension](https://www.udemie.study/extension?utm_source=github&utm_medium=readme&utm_campaign=udemie-releases)

Looking for an alternative to command-line tools such as udemy-dl, or to older desktop downloaders? Udemie is a maintained app with a graphical interface: you sign in to your course platform, pick a course and download it. No terminal and no cookies to copy.

## Install

| System | Where |
| --- | --- |
| Windows | [Microsoft Store](https://apps.microsoft.com/detail/9PBRBQ34R86V) or the installer on [udemie.study/downloads](https://www.udemie.study/downloads?utm_source=github&utm_medium=readme&utm_campaign=udemie-releases) |
| Linux | [Snap Store](https://snapcraft.io/udemie) or the `.deb` package on [udemie.study/downloads](https://www.udemie.study/downloads?utm_source=github&utm_medium=readme&utm_campaign=udemie-releases) |

The Free plan needs no payment card. [Compare Free, PRO and Lifetime](https://www.udemie.study/pricing?utm_source=github&utm_medium=readme&utm_campaign=udemie-releases).

## What it doesn't do

- Udemie only reaches the courses your own account can open. It does not bypass payment, enrollment or DRM: lessons protected with DRM are marked as unsupported and skipped. [How Udemie handles protected lectures](https://www.udemie.study/blog/how-udemie-handles-drm-protected-lectures?utm_source=github&utm_medium=readme&utm_campaign=udemie-releases)
- Udemie is not affiliated with Udemy, Coursera or LinkedIn.

## About this repository

This repository holds **only the CI workflows** that build Udemie's releases. The application source is private: each build fetches it with a read-only deploy key, builds the Linux (`.deb`, Snap) and Windows packages, and publishes them. Builds are started by hand by the maintainer; nothing here runs on pushes or pull requests.

Questions or problems: [udemie.study/support](https://www.udemie.study/support?utm_source=github&utm_medium=readme&utm_campaign=udemie-releases).
