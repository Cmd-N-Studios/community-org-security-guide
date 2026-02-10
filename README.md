# A Guide to Privacy Best Practice in Community Organizations
This guide is written for non-technical folks who organize community volunteers. It's focus is not to maximize all possible security, but to balance security with usability.

> For more detailed and comprehensive security guidance, the [EFF's Surveillance Self-Defense](https://ssd.eff.org/) guide is an excellent resource. It covers threat modeling, tool tutorials, and security scenarios for activists, journalists, and community organizers. We also recommend their article on [Building a Community Privacy Plan](https://www.eff.org/deeplinks/2025/02/building-community-privacy-plan).

## What are we trying to avoid
For this document, we are trying most to protect against the **exposure of personal information to outsiders.**

## Types of exposure and actions to take
Statistically, here are the most likely scenarios where this exposure happens and what the best mitigation methods:

### **Physical access to an unlocked device (most common)**: 
#### Examples:
- A new friend comes over to your house and accesses your unlocked computer while you’re in the bathroom.
- Someone takes your phone and quickly shows your face to it to unlock it - now has access to all of your Signal chats.

#### Best Mitigation:
- [ ] **Disable FaceID / TouchID and use a passcode instead.** It is difficult and illegal to compel you to give a passcode from memory, vs. forcing your finger/face to the sensor. (See the EFF's guide on [iPhone](https://ssd.eff.org/module/how-to-get-to-know-iphone-privacy-and-security-settings) and [Android](https://ssd.eff.org/module/how-to-get-to-know-android-privacy-and-security-settings) privacy settings.)
- [ ] **Set a lock password** on your computer:
  - macOS: 
    - System Settings > Lock Screen - Turn display off on battery when inactive for 1 minute
    - System Settings > Lock Screen - Turn display off on power adapter when inactive for 1 minute
    - System Settings > Lock Screen - Require password after… [Immediately]
  - Windows: 
    - Settings → Personalization → Lock screen -> Screen Saver -> Set wait time to 1 minute -> Check “On resume, display logon screen”
    - Settings → Accounts → Sign-in options -> Require sign-in → When PC wakes up from sleep
- [ ] Use a **long but easy to remember** password for your computer:
  - The password: `correct-horse-battery-staple` is **180x more secure** than the password: `Tr0ub4dor&3` ([relevant xkcd](https://xkcd.com/936/))
  - Easy long passwords means you are less tempted to write them down.

### Accidentally giving access to data (common): 
#### Examples:
- Accidentally made a Google docs link use link-sharing
- “I’m X’s friend, can you add me to the Signal group?”
- “This is my new phone, can you add me to the group?”
- An email that looks like it’s from your friend, but actually has one letter different in the address.
#### Mitigations
- [ ] **Do not use shared docs for sensitive info**. Human error over-sharing on Google Docs and other collaborative apps is rampant. **Prefer to send files via [Signal Desktop](https://signal.org/download/).**
  - Even if you use encrypted Proton Docs, it doesn’t prevent you from accidentally sharing it with the wrong person. 
- [ ] **Do not use email** for sensitive communications - Use **Signal**. (See the EFF's guide on [how to use Signal](https://ssd.eff.org/module/how-to-use-signal).)
- [ ] **Verify via a codeword** when user who should already have access to something sensitive is asking again. Your whole team can share a codeword, and you can change it when a team member leaves. Prefer verbal confirmation to text. (See the EFF's guide on [avoiding phishing attacks](https://ssd.eff.org/module/how-avoid-phishing-attacks).)

### Service / Company leaks data
#### Examples:
* Company employee leaks data to bad actor
* Company data is hacked
* Company is sold and merged to hostile company
* Company is legally compelled to hand over data
#### Mitigations:
- [ ] **Use [Signal](https://signal.org/download/) with disappearing messages.** The data on Signal servers are useless without the physical user's device.
- [ ] **Share files using Signal Desktop.** Download the files you receive to a *secure folder* (see below).
- [ ] **Make a secure folder on your computer.** A secure folder is one that even Apple or Microsoft cannot decrypt or access.
  - [ ] **On macOS, enable [Advanced Data Protection (ADP)](https://support.apple.com/en-us/108756)**. This makes every file (not mail/not calendar) on your iCloud and Mac hard drive secure, even from Apple. 
  - [ ] **On Windows, use [VeraCrypt](https://veracrypt.io/en/Downloads.html)** as a drive to store all your sensitive files. You must manually unmount it when you are no longer working on the files. Files in here (when unmounted) are secure, even from Microsoft.
- [ ] **Prefer sharing static files over web-based docs.** Only make a doc collaborative if constant edits by multiple parties are necessary. Much more secure to have 4 people each with a local copy of a file, then to have a cloud service host the file and give 4 people access. 
- [ ] **If you must collaborate live, here are the recommended options:**
  - [ ] **Use native Apple Apps with ADP enabled.** If all users are on macOS/iOS and **all have ADP enabled**, then Apple Notes and Apple Numbers (with sharing) are completely secure and no one can get access unless they get access to your iCloud password - not even Apple. Make sure to share via the sharing function within these apps. This is the easiest option as the UX/UI on these apps are smooth and are mobile friendly.
  - [ ] **Use [Proton Docs](https://proton.me/drive/docs) or [CryptPad](https://cryptpad.fr/) for E2EE collaboration.** The data will stay safe, but we increase the risk of compromised accounts that can log into it. 

## Common Secure Workflows
1. **I need to tell a team member something:** use Signal. 
2. **I need to tell someone outside something:** call them / get them to use Signal. 
3. **I need to tell many people something**: use Signal groups. 
4. **I need to publish a form:** [Jotform - Encrypted Forms 2.0](https://www.jotform.com/encrypted-forms/)
5. **I need to share a file with a team member:** send via Signal (can use Desktop app), make sure they save the file in a secure location. You can zip files if you need to send multiple. 
6. **I need to share a file with someone not on Signal / low tech:** [Bitwarden Send](https://bitwarden.com/products/send/) or [Proton Drive](https://proton.me/drive). Recipients get's a link, enters a password (that you share with them via Signal), and they download it. Note that the file may not be secure on their own machine once downloaded. Try to avoid sending sensitive info that affects people beyond the recipient in this way. 
7. **I need a shared folder for my team:** [Proton Drive](https://proton.me/drive) + secure folder on their own machine once downloaded. 
8. **I need Google Docs style collaboration:** [Proton Docs](https://proton.me/drive/docs). 
   1. Tip, if most of your collaboration is your team adding data, then it is preferred for them to just submit things to a secure form (E.g. [Jotform](https://www.jotform.com/encrypted-forms/))
9. **I need to save contact information on my phone**: With ADP enabled, Apple Contacts on iCloud are secure. Make sure contacts are not merged ones from Google. 
10. **I need to organize a team securely:** [Proton](https://proton.me) (mail, meetings, calendars, docs). 
11. **I need to work at a cafe**: Using public wifi is safe for data if you follow the steps above. If someone is trying to actively track you, then public wifi risks you revealing your location via activity. In that case you can use a VPN ([NordVPN](https://nordvpn.com)/[Proton VPN](https://protonvpn.com)), or you can hotspot to your phone.

## Further Reading
- [EFF Surveillance Self-Defense](https://ssd.eff.org/) - Comprehensive guides on privacy and security tools, threat modeling, and security planning.
- [EFF SSD Tool Guides](https://ssd.eff.org/module-categories/tool-guides) - Step-by-step tutorials for installing and using privacy tools (Signal, Tor, device encryption, 2FA, and more).
- [Building a Community Privacy Plan (EFF)](https://www.eff.org/deeplinks/2025/02/building-community-privacy-plan) - How to develop a collective security strategy for your community or organization.

