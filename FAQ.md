# Frequently Asked Questions

This page answers common questions about Parrot, including privacy, security, troubleshooting, and configuration.

Parrot is a customized browser based on Firefox/LibreWolf technology. Some settings and behaviors may differ from standard Firefox or upstream LibreWolf. Instructions can also vary between releases and operating systems.

If your question is not answered here, check the [Parrot Browser repository](https://github.com/BentendoYT/Parrot-Browser) and its issue tracker before reporting a new problem.

## General Questions

### I have a problem. Where can I report it?

First, make sure you are using a recent version of Parrot. Search the issue tracker for existing reports describing the same problem.

If the issue has not already been reported, open a new issue with the following information:

- Your Parrot version.
- Your operating system and version.
- The steps needed to reproduce the problem.
- What you expected to happen and what happened instead.
- Relevant error messages or screenshots, if applicable.

Never include passwords, session cookies, private keys, or other sensitive information in a bug report.

### Is Parrot available for Android or iOS?

An Android version of Parrot is planned. An iOS version may follow in the future, but no release date has been announced.

For now, Parrot is focused on desktop platforms. Mobile availability and supported features will be announced through the official project repository.

### Which search engine does Parrot use?

Parrot uses [Startpage](https://www.startpage.com/) as its default search engine.

Startpage is designed to provide private web searches without directly exposing your searches to the websites you visit. 

### How can I contribute to Parrot?

Contributions, bug reports, documentation improvements, and suggestions are welcome.

Before opening an issue or submitting a change:

1. Check the existing issues and discussions for related reports.
2. Read the project's contribution instructions, if available.
3. Describe the problem and explain why the proposed change is useful.
4. Test your changes where possible and keep pull requests focused.

Please do not assume that every setting or patch from upstream Firefox or LibreWolf should be included in Parrot. Changes should fit the project's goals and existing configuration.

### Where can I find the source code?

The source code is available in the [Parrot Browser repository](https://github.com/BentendoYT/Parrot-Browser). Check the repository for build instructions, releases, licensing information, and project-specific documentation.

## Security and Privacy

### How often is Parrot updated?

Parrot depends on upstream browser components, so keeping those components up to date is important for security.

Check the project's official releases and update instructions for the latest available build. Do not assume that a new Firefox release automatically means a corresponding Parrot release is already available.

Security fixes can be important even when you do not notice any visible changes.

### Does Parrot make connections in the background?

A modern browser may contact external services for necessary functions, such as extension updates, security data, DNS resolution, or other configured features.

The exact connections depend on the browser version and its configuration. If you want to understand a particular connection, identify the responsible feature or service before blocking it.

Blocking every background connection indiscriminately can break security features, updates, or normal browser functionality.

### Does Parrot support DNS-over-HTTPS (DoH)?

Parrot includes a DoH configuration using NextDNS. The effective behavior depends on the current build and its settings.

DNS-over-HTTPS encrypts DNS queries between your browser and the selected resolver. This can protect DNS queries from being read or modified by observers on the local network.

However, DoH does not make you anonymous. The resolver may still see the domains you look up, and websites can still observe connections to their servers.

When choosing a DNS provider, consider its privacy policy, logging practices, jurisdiction, and reliability. Also check whether another application, your operating system, or your network is already handling DNS.

### Does DoH replace a VPN?

No. DoH protects DNS queries between the browser and its resolver. It does not encrypt all network traffic or hide your public IP address from websites.

A VPN changes how your network traffic is routed, but it also introduces trust in the VPN provider. Neither a VPN nor DoH alone guarantees anonymity.

### Can Parrot hide my public IP address?

No. Websites normally receive your public IP address when your browser connects to them, unless another service routes the connection on your behalf.

A VPN can change the IP address visible to a website. The Tor Browser is designed for a different purpose: providing anonymity through the Tor network while reducing browser fingerprintability.

If you need Tor's anonymity protections, use the [official Tor Browser](https://download.torproject.org/tor-browser-for-desktop/) rather than assuming that routing another browser through Tor provides equivalent protection.

### What is browser fingerprinting?

Browser fingerprinting uses characteristics of your browser and device to help distinguish you from other visitors. These characteristics can include screen dimensions, graphics capabilities, fonts, language settings, and browser APIs.

Fingerprinting protections try to reduce how much identifying information websites can obtain or make users' browsers more alike.

No browser can guarantee that every form of fingerprinting is prevented.

### Why isn't First Party Isolation (FPI) enabled by default?

Parrot uses Dynamic First Party Isolation (dFPI) instead of FPI. The two mechanisms do not work well together. dFPI is a newer implementation that generally causes fewer website compatibility issues and is included with Strict Tracking Protection.

With dFPI enabled, containers and container extensions are generally unnecessary for isolating cookies and other site data. However, containers can still be useful if you want to separate multiple accounts or browsing sessions on the same website.

### Should I install many extensions?

Generally, no. Every extension adds code, permissions, and potential compatibility or security issues. Some extensions can also make your browser configuration more distinctive.

Install only extensions you genuinely need, obtain them from trusted sources, and review their permissions. Keep them updated and remove extensions you no longer use.

See the [Recommended Add-ons](https://github.com/BentendoYT/Parrot-Browser/wiki/Recommended%E2%80%90Add%E2%80%90ons) page for suggestions.

### Why is the built-in password manager disabled?
Parrot's built-in password manager is available if you prefer to use it. However, we recommend using a dedicated password manager that better suits your security needs and preferences.

Consider one of the options listed on the [Recommended Add-ons](https://github.com/BentendoYT/Parrot-Browser/wiki/Recommended%E2%80%90Add%E2%80%90ons) page for additional password management solutions.

### How do I install an extension if the official store is unavailable?

Use the extension developer's official website or official source-code repository to find supported installation methods.

Do not download extensions from random websites or third-party download portals. A repackaged extension may contain unwanted or malicious code.

Before installing an extension manually, verify that the download comes from the legitimate developer and is compatible with your browser.

### Does Parrot block every advertisement and tracker?

Blocking depends on the enabled protections, installed extensions, filter lists, and website behavior.

If your build includes uBlock Origin, its filter lists and settings determine much of its blocking behavior. Browser-level tracking protections may provide additional defenses.

No blocking configuration catches everything. Some websites may also require adjustments to work correctly.

### Can I use Parrot for sensitive activities?

Parrot can provide privacy and security features, but no browser eliminates every risk.

For sensitive activities, keep the browser and operating system updated, use strong unique passwords, enable multifactor authentication where available, and be careful with downloads and website permissions.

Your privacy also depends on the websites you visit, the accounts you use, your network, and your device.

### Should I enable WebGL?

WebGL allows websites to display hardware-accelerated graphics, including interactive 3D content and maps.

Graphics capabilities can contribute to browser fingerprinting, but disabling WebGL may break websites or applications that rely on it. Leave the setting at its intended default unless you have a specific reason to change it.

If a trusted website stops working, check whether its functionality requires WebGL before changing broader privacy settings.

### How do I toggle JavaScript JIT per site?

To enable or disable JavaScript Just-In-Time (JIT) compilation for a specific website, click the shield icon in the address bar and toggle **Enable JavaScript JIT**. This permission applies to the website's apex domain and all its subdomains.

Disabling JIT can reduce the attack surface by preventing JavaScript from using JIT compilation. However, JavaScript may run more slowly, and WebAssembly will not function when JIT is disabled.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/a06218aa-f48c-4b06-a761-6741df6b3c4a" />

You can also view and manage configured JIT permissions under **Settings > Permission and Data > Permissions > JavaScript JIT**.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/1d0a13e5-e7d7-49d5-bf2c-14550c5fc2b1" />

To disable JIT by default for all websites, go to **Privacy and Security > Additional Protections > Disable JavaScript JIT by default**.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/e06e5135-e8fb-42ce-b1b8-bcc21f3fefc7" />

### Why do some websites display broken or striped images?

Some websites rely on browser graphics APIs, including canvas, to process or display images. Fingerprinting protections or blocked permissions may interfere with those operations.

If a trusted website is affected, check the browser's site permissions and privacy settings. Allow additional access only when necessary, and avoid disabling all fingerprinting protection to fix a single website.

### Does Parrot protect me from malware?

No browser can guarantee protection against malware, phishing, malicious downloads, or compromised websites.

Keep your browser and operating system updated, download software from trustworthy sources, and review unexpected permission requests carefully. Security software can provide additional protection, but it is not a substitute for cautious browsing.

### Does Parrot protect me from phishing?

Browser protections and content-blocking tools may help prevent access to some malicious websites, but new phishing sites can appear before they are identified.

Check website addresses carefully, avoid unexpected login links, and never enter account credentials on a page simply because it looks familiar.

## Usability and Troubleshooting

### A website does not work correctly. What should I do?

Start with the following checks:

1. Reload the page and check whether the problem persists.
2. Check the site's permissions and relevant privacy protections.
3. Test whether a specific extension or blocking rule is responsible.
4. Check whether the same issue occurs on another trusted browser or in a clean Parrot profile.

Do not immediately disable every privacy or security feature. Change one setting at a time so you can identify the cause and restore your original configuration.

### Why do some websites ask me to accept cookies repeatedly?

Browser settings, site permissions, and automatic data-clearing behavior can prevent websites from retaining cookies or other stored data.

Check whether the site is allowed to store cookies and whether your browsing data is cleared when the browser closes. If you trust the site and need to stay signed in, configure an appropriate site-specific exception if supported.

### Why am I logged out when I restart the browser?

This can happen when cookies or site data are removed on shutdown, when you use a private browsing session, or when a website invalidates your login.

Check your history and data-clearing settings, as well as any site-specific exceptions. Some websites also expire sessions independently of your browser configuration.

### How do I stay logged into specific websites?

To stay logged in to specific websites, add an exception under Settings > Privacy & Security > History > Manage Exceptions. Add the exception before logging in, and include both the http and https versions of the domain.

For example, if you want to stay logged in to www.example.com, enter example.com and select Allow. Both protocol versions should appear in the list. Save your changes before logging in.

You can also add the current website directly from the address bar. Click the shield icon and enable Always store cookies/data for this site. To remove the exception later, disable the same option.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/2c4f24cf-e636-46ad-ad44-9350eed61d37" />

### Why does Parrot force light theme?

This is one of the privacy measures that comes with RFP (Resist Fingerprinting). If you care about fingerprinting protection, you should **never** alter RFP behavior in any way.

If you still want a dark theme for web content, Parrot comes with the **Dark Reader** extension preinstalled, which applies a dark theme to websites automatically.

### Why is session restore not working?

Session restoration depends on the browser's session settings and whether the necessary session data is retained.

Check the startup settings and any options that clear history or site data on shutdown. Private browsing sessions may behave differently from ordinary browsing sessions.

### Why is a website asking for permission to send notifications?

Websites can request permission to send notifications through the browser. Only allow notifications from sites you trust and where they are genuinely useful.

If you do not want these prompts, open the browser's site-permission settings and look for the Notifications option. The exact location can vary by version.

### Why does a video or audio player not work?

Media playback can depend on website compatibility, browser permissions, codecs, DRM support, autoplay restrictions, and graphics acceleration.

Check the site's permissions and the browser's media settings first. Some streaming services require DRM support, while other sites may need permission to play media automatically.

### What is DRM, and should I enable it?

Digital Rights Management (DRM) is technology used by some content providers to restrict how protected media is played.

Some streaming services require DRM support. Enabling it can increase compatibility, but it also introduces additional software components and potential privacy considerations.

Only enable DRM if you need it for a service you trust. Check Parrot's settings and documentation for the supported configuration in your version.

### How do I allow playback of DRM-controlled content? When should I allow it?

By default, Parrot disables support for playback of DRM-controlled content due to privacy, security, and [freedom](https://www.eff.org/issues/drm) concerns.

DRM can expose unique client IDs and system information, such as your CPU, operating system, device, and installed Content Decryption Modules (CDMs). This information can contribute to browser fingerprinting and tracking. DRM also increases the browser's attack surface.

While most websites work without DRM, some streaming services require it for media playback.

You can enable DRM support under **Settings > General > Digital Rights Management (DRM) Content**.

When DRM is enabled, Parrot also provides a permission to control whether individual websites can use it. We recommend allowing DRM playback only on websites that require it to function correctly.

Some websites and services that may require DRM for media playback include:

- Amazon Prime Video
- Apple TV
- Disney+
- HBO Max
- Hulu
- Netflix
- Peacock
- Plex
- Sling
- Spotify

### Why is the browser displaying a certificate or TLS error?

Certificate and TLS errors can indicate an expired certificate, an incorrectly configured website, an incorrect system clock, or a connection being intercepted by another program or network device.

Check your system date and time, try again later, and verify that the website's address is correct.

Do not bypass certificate warnings on websites where you enter passwords or other sensitive information. If an antivirus program, proxy, or network filter is inspecting HTTPS traffic, investigate that configuration instead of weakening browser certificate checks.

### Why is a download blocked or interrupted?

The browser, an extension, your operating system, or security software may block a download.

Verify that the file comes from a trustworthy source and check the displayed warning before deciding what to do. Do not disable security protections merely to download an unknown file.

### Why is the browser slow or using a lot of memory?

Performance depends on the number of open tabs, website complexity, extensions, hardware, and graphics settings.

Try closing unused tabs, updating the browser, and checking whether a particular extension or website causes the problem. If necessary, test with a clean profile before changing advanced settings.

### How do I change my default search engine?

Open the browser's settings and locate the Search section. Choose a supported search engine from the available options.

The names and locations of settings can change between versions. Some search providers may require a supported search-engine definition before they can be added.

### Can I use Firefox Sync?

Yes. Parrot Browser supports Firefox Sync, allowing you to synchronize bookmarks, passwords, browsing history, open tabs, and other supported data across your devices.

Sign in to your Firefox account through the browser's Sync settings and choose which data you want to synchronize.

Keep in mind that synchronizing settings across multiple installations may overwrite preferences or transfer configurations you did not intend to change.

### How do I reset Parrot?

Resetting a browser profile can remove extensions, site permissions, cookies, history, and customized settings. The exact result depends on the reset method.

Before resetting, back up any important bookmarks or other data you want to keep. Do not delete profile folders manually unless you understand where your data is stored and have verified the backup.

Windows-Specific Questions

Windows shows a security warning when I open Parrot. Is it safe?

A warning alone does not establish whether a program is safe or malicious. Check that you downloaded Parrot from the project's [official release source](https://github.com/BentendoYT/Parrot-Browser/releases/latest) and verify any available signature or checksum information.

If Windows identifies an unknown publisher, that means it cannot verify the publisher through the available signature information. It does not, by itself, prove that the file is malicious or safe.

Do not ignore a warning if the download source is uncertain or the file differs from the published release.

My antivirus flags Parrot. What should I do?

First, verify the file's origin and check the antivirus detection details. False positives can occur, but genuine threats must not be dismissed without investigation.

Do not add a broad antivirus exclusion just to make the warning disappear. If you believe the detection is incorrect, report it to the antivirus vendor and provide the relevant release information to the Parrot maintainers.

Why is Parrot missing from the Start menu or desktop?

This can happen if the browser was extracted from an archive rather than installed through an installer, or if shortcuts were removed.

Check where you extracted or installed the browser and consult the instructions supplied with that release. Avoid moving application files while the browser is running.

How do I update Parrot on Windows?

Use the update method documented for your installation and the official release channel. If your installation does not update automatically, check for a newer release and follow its installation instructions.

Before replacing an installation, make sure you know where your browser profile is stored. Application files and profile data are separate, but you should always protect important data before performing maintenance.

Where is my browser profile stored?

The profile contains user data such as bookmarks, settings, extensions, and session information. Its location depends on the build and the profile configuration.

For troubleshooting, use the browser's built-in profile information page if available, or consult the project's documentation. Back up the profile before making changes.

Final Notes

Parrot is a continuing project, so behavior and configuration may change between releases. When instructions in this FAQ do not match your installation, prioritize the documentation for your current version.

For project-specific questions and bug reports, visit the [Parrot Browser repository](https://github.com/BentendoYT/Parrot-Browser).