# null Dallas 2026 | Beyond Secure Desktop: Breaking and Hardening Windows Desktop Isolation

## Talk

- **Speaker:** Igor Korkin, PhD
- **Event:** Second null Dallas chapter meeting, *Purple Teaming — Breaking & Hardening*
- **Organizer:** [null Dallas](https://www.null.community/chapters/54-null-dallas), Dallas, Texas, USA. Shivam Dhar announced the chapter with Nimish and Monish as co-leads.
- **Community sponsor:** Knight Secured
- **Date and format:** December 5, 2026, live online via Zoom. The meeting ran from 9:00 to 11:00 a.m. Central Time.
- **Talk slot:** Agenda item 03, 15 minutes plus 5 minutes for Q&A, in English
- **Project:** [DesktopRanger on GitHub](https://github.com/IgorKorkin/DesktopRanger)
- **Recording:** YouTube link to follow.
- **Credential:** [View on Credsverse](https://credsverse.com/credentials/1693a19e-2a70-4804-9323-55b5bd56f6a2?preview=1)

## Abstract

How much protection does a separate Windows desktop offer when a user types a password? Igor Korkin compared keyboard input capture across the tested configurations of KeePass, VeraCrypt, Devolutions Remote Desktop Manager, and the Windows logon desktop. In the Remote Desktop Manager test, Windows hooks were blocked while Raw Input still captured input. The Winlogon test required SYSTEM privileges.

The talk then examined access to the desktop itself. In the DesktopRanger experiment, the keylogger could not open the protected desktop and captured no keyboard input.

## Full description

Business applications still ask users to type secrets: password-manager master keys, protected document passwords, recovery phrases, signing PINs, and confidential notes. A common Windows defense is to move sensitive workflows from the Default desktop to a separate desktop. This stops many basic keyloggers—but does it still hold when the attacker already controls the endpoint?

This talk examines Windows desktop isolation from a Man-at-the-End (MATE) perspective. I will show how a high-privilege user-mode adversary can enumerate desktops, open them by name, switch execution to them, or launch a keylogger helper directly inside a target desktop. Once attached, familiar interception techniques such as SetWindowsHookEx, GetAsyncKeyState, Raw Input, and DirectInput become relevant again.

We will then look at how real applications use desktop isolation and why simply creating a “secure” desktop is not a complete security boundary.

The defensive part introduces DesktopRanger, an open-source research prototype that hardens Windows desktop isolation by controlling the protected desktop lifecycle: restrictive security descriptors, temporary access only during legitimate application launch, and Window Station-level control of desktop enumeration.

The evaluation uses Windows 11 25H2 x64 and a custom adversary prototype under user, administrator, and NT AUTHORITY\SYSTEM contexts. The result is a practical attack-and-defense story about turning an old Windows isolation primitive into a stronger boundary for sensitive user input.

## Official announcements and program

- [Event announcement on Luma](https://luma.com/3hbihs5n)
- [Shivam Dhar’s introduction to the Dallas chapter](https://www.linkedin.com/posts/shivamdhar_nulldallas-nullcommunity-cybersecurity-activity-7493663911867682816-ffJr)

<p align="center">
  <img src="photo_5231198608537889278_y.jpg" width="600" alt="null Dallas announcement for Purple Teaming — Breaking &amp; Hardening">
</p>
<p align="center">
  <img src="photo_5206599647206515314_y.jpg" width="500" alt="Speaker poster for Igor Korkin’s Windows desktop isolation talk">
</p>
<p align="center">
  <img src="photo_5229130710633884692_w.jpg" width="600" alt="Meeting agenda listing Igor Korkin as the second technical speaker">
</p>

## How to Cite

### ГОСТ

Коркин И. Ю. Beyond Secure Desktop: Breaking and Hardening Windows Desktop Isolation : онлайн-доклад на второй встрече сообщества null Dallas «Purple Teaming — Breaking & Hardening», 5 декабря 2026 г. Организатор — null Dallas, Даллас, США.

### APA 7

Korkin, I. (2026, December 5). *Beyond secure desktop: Breaking and hardening Windows desktop isolation* [Online presentation]. null Dallas, Purple Teaming — Breaking & Hardening.
