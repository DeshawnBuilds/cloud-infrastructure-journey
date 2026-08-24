# Study Notes — Software Types, Application Architecture, and Delivery Methods

**Date:** 2026-08-23
**Course:** CompTIA Tech+ (Vegas PBS / ed2go), Chapter 20 — Objective 3.3, Lesson 7 Chapter 3
**Status:** In progress — Phase 1 (Core IT)

## Software categories (Chapter 20)

- **Productivity software** — word processors, spreadsheets, presentation software, web browsers, visual diagramming tools. Common enough that admins install it on nearly every managed system.
- **Collaboration software** — email clients, conferencing software (Zoom, Teams, Skype), online workspaces.
- **Instant messaging software** — narrower slice of collaboration, focused specifically on real-time text (WhatsApp, Slack, Telegram). Distinguished from conferencing software by purpose, not by product — some tools (Teams) do both.
- **Web-browsing software** — Chrome, Firefox, Safari.
- **Remote support software** — TeamViewer, AnyDesk, Microsoft Remote Desktop. Lets IT/helpdesk access and control a device remotely for troubleshooting, installs, or updates.

## The real skill being tested

The practice questions in this chapter aren't testing definitions — they're testing "given a scenario, which purpose-built tool fits best, even when multiple tools could technically work." Example: quick charts from survey data points to spreadsheet, not database (overkill) or flat file (no chart capability). Real-time team communication during a complex migration points to instant messaging, not spreadsheet/presentation/diagramming software (none of which are designed for real-time back-and-forth).

**Exam clue:** when several answers seem technically possible, look for the purpose signal word ("quickly," "real-time," "track finances") — it usually points to the one tool actually designed for that specific job.

## Single-platform vs. cross-platform applications

- **Single-platform app** — compiled for one specific OS. A developer might maintain multiple versions of the same software, each compiled separately, but each compiled version is still single-platform.
- **Cross-platform app** — runs on multiple OSs/devices because of multi-tier architecture: the client (browser) is one tier, the server is another. The server does the processing; the client only captures input and displays output. The app is written for compatibility with the server, not with any specific client OS.

### Real-world examples

- **Single-platform:** Final Cut Pro (macOS only), older boxed PC games compiled specifically for Windows, legacy Windows-only enterprise software
- **Cross-platform:** Gmail, Slack, Netflix, Google Docs — all work the same across devices because the actual processing happens server-side; the browser is just a thin client

## Application delivery methods

- **Locally installed** — gives maximum control: the organization decides the version, update timing, security settings, and offline access. Nothing depends on a vendor's servers or uptime.
- **Cloud-hosted/cross-platform** — trades control for flexibility and easy multi-device access. The vendor controls updates, data location, and availability.

Core tradeoff: **maximum control → locally installed. Maximum flexibility/accessibility → cloud-based.**

## Practice question worked through

Scenario: a business wants employees on Windows laptops, personal MacBooks, and Android phones to access the same tool without installing different versions per device.

**Correct answer:** cross-platform application accessed through a browser — because the browser is the client tier, and the actual application logic runs on the server. The OS underneath the browser doesn't matter, because the browser is the only thing that needs to be compatible with the device.

## Next step

Continue into Chapter 21 (Web Browsers), then Chapter 37 (Software Licensing).
