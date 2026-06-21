# Protecting Your Privacy from Meta (Facebook, Instagram, WhatsApp)

This guide helps you stop Meta from quietly tracking what you do on the internet – even on websites that have nothing to do with Facebook or Instagram. You can still use Meta's services when you need to; you'll just be doing it on your terms.

---

## Contents

1. [What You Need](#what-you-need)
2. [Why This Matters](#why-this-matters)
3. [Step 1 – Start Clean](#step-1--start-clean)
4. [Step 2 – Install Three Extensions](#step-2--install-three-extensions)
5. [Step 3 – Strengthen Your Browser's Privacy Settings](#step-3--strengthen-your-browsers-privacy-settings)
6. [How the Protection Works](#how-the-protection-works)
7. [WhatsApp – All Platforms](#whatsapp--all-platforms)
   - [Permissions to restrict](#permissions-to-restrict)
   - [On Linux](#on-linux)
   - [On Mac](#on-mac)
   - [On Windows](#on-windows)
   - [On Android](#on-android)
   - [On iOS](#on-ios)
8. [Ongoing Habits](#ongoing-habits)

---

## What You Need

**Browser:** Firefox or Zen Browser (both work identically for this guide – Zen is built on Firefox)

**Time required:** About 20–30 minutes to set everything up

**Technical level required:** None – every step is point-and-click

---

## Why This Matters

Every time you visit a website that has a Facebook "Like" button, an Instagram widget, or a Meta ad, Meta's software runs in the background and records your visit – even if you never click anything. Over time, Meta builds a detailed profile of your interests, habits, and life from this data, and uses it to target you with ads.

This guide sets up three layers of defense:

1. **Isolation** – Meta can only see what happens inside Facebook/Instagram tabs, not the rest of your browsing
2. **Blocking** – Meta's hidden tracking scripts are blocked before they even load
3. **Fingerprint protection** – Your browser becomes harder to recognize and follow across sites

---

## Step 1 – Start Clean

Before setting up protection, remove all existing Meta data from your browser. Any tracking data already collected stays with Meta, but this ensures there is no leftover session data that could link your new setup to your old browsing.

### Clear your browser history and cookies

Open your browser settings:

> **Menu (☰) → Settings → Privacy & Security → Cookies and Site Data → Clear Data**

Check these three boxes and click **Clear**:

- **Browsing & download history** – the list of sites you've visited
- **Cookies and site data** – saved logins; you'll need to log back into sites after this
- **Cached files and pages** – temporary copies sites store to load faster

### Remove leftover Meta data

After the general clear, search for and delete any remaining Meta-specific data:

> **Settings → Privacy → Manage Cookies**

In the search box, look up and delete each of these one at a time:

`facebook.com` · `instagram.com` · `whatsapp.com` · `messenger.com` · `meta.com` · `fbcdn.net` · `connect.facebook.net`

---

## Step 2 – Install Three Extensions

Extensions are small add-ons that give your browser extra abilities. Install all three – they work together.

| Extension | What it does |
|---|---|
| **Facebook Container** (by Mozilla) | Puts all Meta sites in a separate "box" so they can't see what you do elsewhere |
| **uBlock Origin** | Blocks Meta's hidden tracking scripts from loading at all |
| **Canvas Blocker** | Makes your browser harder to recognize and follow across sites |

Search for each by name in your browser's extension store:

> **Menu (☰) → Add-ons and Themes** → search the extension name → click **Add to Firefox**

### After installing uBlock Origin – add extra blocking lists

uBlock Origin comes with basic protection, but you can make it stronger by turning on additional filter lists. These are regularly updated databases of known tracking domains.

Open uBlock Origin's settings:

> **Click the uBlock Origin icon in your toolbar → click the gear icon (Dashboard) → Filters lists tab**

> If you don't see the uBlock Origin icon, it may be hidden in the extensions menu – click the **puzzle piece icon** (🧩) near the top-right of your browser window to find it. You can pin it to the toolbar from there for easier access.

Enable these four lists by checking their boxes:

- **EasyPrivacy** (under the Privacy section)
- **AdGuard Tracking Protection** (under the Privacy section)
- **Peter Lowe's Ad and Tracking Server List** (under the Multipurpose section)

Then click **Apply changes**.

#### Block Meta's main tracking scripts

Still in uBlock Origin's Dashboard, go to the **My Filters** tab and paste in these four lines exactly as shown:

```
||connect.facebook.net^
||pixel.facebook.com^
||an.facebook.com^
||graph.facebook.com^$third-party
```

Click **Apply changes**. These lines tell uBlock Origin to block the specific Meta scripts that track you across the web.

---

## Step 3 – Strengthen Your Browser's Privacy Settings

### Enhanced Tracking Protection – set to Strict

Firefox and Zen include built-in tracking protection. Make sure it's set to its strongest level:

> **Settings → Privacy & Security → Enhanced Tracking Protection → select Strict**

Strict mode blocks more trackers than the default Standard setting.

---

## How the Protection Works

- **Facebook Container** is like a glass box around Facebook and Instagram. Meta can see everything you do inside the box, but cannot see anything you do outside it. If a website has a Facebook widget embedded on it, that widget loads inside the box and cannot link your visit to your account.

- **uBlock Origin** blocks Meta's scripts from loading in the first place. The most important one is `connect.facebook.net` – Meta embeds this on millions of ordinary websites to track visitors. With uBlock Origin active, that script never even downloads.

- **Canvas Blocker** changes the tiny details your browser reveals about itself, making you harder to identify and follow across different sites without relying on cookies.

---

## WhatsApp – All Platforms

WhatsApp connects directly to Meta's servers – bypassing everything you set up above. The Facebook Container, uBlock Origin, and your browser settings have zero effect on it, on any device.

Using WhatsApp at all means Meta can see your message metadata, contact list, and usage patterns. The goal here is to limit what the app can access on your device, not to stop Meta from knowing you use WhatsApp.

### Permissions to restrict

Every OS lets you control what WhatsApp can access. The recommendations are the same across all platforms:

| Permission | Recommended |
|---|---|
| **Camera** | Deny unless you use video calls |
| **Microphone** | Allow – needed for voice messages and calls |
| **Contacts** | Deny if preferred; the app still works but shows phone numbers instead of names |
| **Photos / Gallery** | Deny – you can still share images by picking files manually |
| **Files and Folders** | Limit to Downloads only |
| **Location** | Deny – WhatsApp does not need your location to function |
| **Background activity** | Disable if your OS allows it – prevents the app from running and collecting data when you are not using it |

---

### On Linux

WhatsApp has no official Linux app. The most common third-party options are:

| App | Flatpak ID |
|---|---|
| ZapZap | `com.rtosta.zapzap` |
| Whatsie | `io.github.mimbrero.WhatsAppDesktop` |
| WhatsApp for Linux | `com.github.eneshecan.WhatsAppForLinux` |

These are installed through **Flatpak**, a system that runs apps in a sandboxed container. Use **Flatseal** – a graphical tool – to apply the permission restrictions above.

Install Flatseal from your software center (search "Flatseal"), or run:

```bash
flatpak install flathub com.github.tchx84.Flatseal
```

Open Flatseal, select your WhatsApp app from the left-hand list, and apply these settings:

- **Filesystem:** remove `home`; keep `xdg-download`, `xdg-documents`, `xdg-pictures`
- **Devices:** disable `all` unless you use a webcam for video calls
- **Network:** leave on
- **Audio:** leave on

After any app update, reopen Flatseal and verify your settings – updates can reset permission overrides.

**Optional – OpenSnitch (network firewall):** OpenSnitch lets you approve or block each server connection an app makes. Allow `*.whatsapp.net` and `*.whatsapp.com`; block `*.facebook.com` and `*.fbcdn.net`.

```bash
sudo dnf install opensnitch opensnitch-ui   # Fedora
sudo systemctl enable --now opensnitchd
```

---

### On Mac

Download WhatsApp from the Mac App Store or from whatsapp.com. The App Store version runs under Apple's sandbox, which adds a small automatic layer of restriction.

To apply the permission restrictions above:

> **System Settings → Privacy & Security**

Find each category (Camera, Microphone, Contacts, Photos, Files and Folders) and adjust WhatsApp's access accordingly.

**Optional – Little Snitch (network firewall):** Little Snitch monitors and controls which servers each app connects to. It is paid (~€45 one-time) and prompts you on each new connection. Allow `*.whatsapp.net` and `*.whatsapp.com`; deny `*.facebook.com` and `*.fbcdn.net`.

---

### On Windows

Download WhatsApp from the Microsoft Store or from whatsapp.com.

To apply the permission restrictions above:

> **Settings → Privacy & Security**

Scroll the left-hand list and find each category (Camera, Microphone, Contacts) to toggle WhatsApp's access.

**Optional – GlassWire (network monitor):** GlassWire shows which servers each app connects to. A free tier covers basic monitoring; the paid version adds blocking. Find WhatsApp in its app list and block connections to `*.facebook.com` and `*.fbcdn.net` while leaving `*.whatsapp.net` and `*.whatsapp.com` open.

---

### On Android

Download WhatsApp from the Google Play Store.

To apply the permission restrictions above:

> **Settings → Apps → WhatsApp → Permissions**

Toggle each permission (Camera, Microphone, Contacts, Storage, Location) individually. For any permission you want to restrict, tap it and select **Deny** or **Only while using the app** where available.

To limit background activity:

> **Settings → Apps → WhatsApp → Battery → Restricted**

This prevents WhatsApp from running in the background when you are not actively using it. You will still receive messages; they will just arrive slightly later.

**Optional – NetGuard (network firewall):** NetGuard is a free, open-source app that acts as a local VPN to control which apps can reach the internet and which servers they connect to. It requires no root access. You can allow WhatsApp to reach `*.whatsapp.net` while blocking other Meta domains. Search for NetGuard on F-Droid or GitHub (it was removed from the Play Store).

---

### On iOS

Download WhatsApp from the App Store.

To apply the permission restrictions above:

> **Settings → WhatsApp**

Each permission (Camera, Microphone, Contacts, Photos, Location) appears as a toggle. iOS also lets you set Location to **Never**, **While Using the App**, or **Always** – choose **Never**.

To limit background activity:

> **Settings → General → Background App Refresh → WhatsApp → Off**

iOS sandboxes apps more strictly than other platforms, so WhatsApp already has limited access to the rest of your phone by default. There is no practical per-app network firewall available on iOS for regular users.

---

## Ongoing Habits

A few simple habits keep your protection effective over time:

- **Only open Meta sites in Firefox or Zen.** None of this protection exists in other browsers – Chrome, Edge, Safari, Brave, and others do not have the Facebook Container or your configured extensions. If you open Facebook or Instagram in a different browser, even by accident, Meta can track you freely from that session.

- **Facebook Container handles Meta links automatically.** When you click a Facebook or Instagram link anywhere – in an email, a chat, another website – the extension intercepts it and opens it safely inside the container. You don't need to do anything; just let it redirect.

- **Clear the container's data occasionally.** When you are on a Facebook or Instagram page, you will see a blue fence icon on the left side of the address bar. Click it, then click **Clear Container Data**. This removes any tracking data that built up inside the container.

- **Keep uBlock Origin's lists up to date.** They update automatically in the background, but you can force a refresh anytime: click the uBlock Origin icon in your toolbar (or the puzzle piece menu if it's hidden) → click the gear icon → **Filter Lists** tab → **Update now**.

- **After WhatsApp app updates, re-check permissions.** Updates can reset permission overrides. On Linux, reopen Flatseal; on Mac, check System Settings → Privacy & Security; on Windows, check Settings → Privacy & Security; on Android, check Settings → Apps → WhatsApp → Permissions; on iOS, check Settings → WhatsApp.
