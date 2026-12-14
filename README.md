# Domain Health Auditor

**Copyright © 2026 Shawn DuRee. All rights reserved.** Proprietary software. This repository holds only the official downloads and documentation. The source code is not public. Use is governed by [LICENSE.txt](LICENSE.txt).

Domain Health Auditor is a Windows tool for IT administrators. It checks Active Directory against current security best practices and makes common fixes (unlocking, disabling and moving accounts) simple, confirmed and logged.

> ⚠️ **Version 1.0.x is a beta (pre-release).** It has been tested against a demonstration directory but not yet across a wide range of production domains. Run it read-only first, check its findings before acting on them, and test any change on a small number of accounts.

## Screenshots

![21 checks ranked by severity, with inactive accounts selected](screenshots/dha-stale-accounts.png)
*21 best-practice checks ranked by severity. Pick one to see the affected accounts, why it matters and how to fix it.*

![Locked-out accounts with lockout time and bad password count](screenshots/dha-lockouts.png)
*Locked-out accounts read live from the PDC emulator, ready to unlock (after you confirm) in change mode.*

<sub>Screenshots use the built-in fictional demo domain (demo.example) in the 14-day trial.</sub>

## Download

Get the latest version from **[Releases](../../releases)**:

| File | What it is |
|---|---|
| `DomainHealthAuditor-<version>-x64.msi` | Windows installer (recommended). Installs to Program Files, adds shortcuts, appears in Installed apps. |
| `DomainHealthAuditor.exe` | Portable version: a single file that runs without installing. |
| `*.sha256` | SHA-256 checksums for verifying downloads. |

Check a download in PowerShell: `Get-FileHash .\DomainHealthAuditor.exe -Algorithm SHA256` and compare the result with the `.sha256` file.

**Requirements:** 64-bit Windows 10/11 or Windows Server 2016+, a domain-joined PC (or one that can reach a domain controller), and a domain account. The program and installer are not yet code-signed, so Windows SmartScreen may show "Windows protected your PC". Choose **More info ▸ Run anyway** only if the checksum matches.

## What it checks

- **Account lockout:** locked-out accounts (with unlock), and a review of the lockout and password policy
- **Stale accounts:** users and computers that haven't signed in for N days (with disable / move)
- **MFA:** users with no MFA method registered (needs a Microsoft Entra ID connection; see below)
- **Passwords:** never-expiring, old, not required, reversible encryption, Guest enabled
- **Privileged access:** members of admin groups (including nested groups), unused admin accounts, admins not protected from delegation, leftover adminCount
- **Kerberos:** accounts without pre-authentication, unconstrained delegation, admin accounts with SPNs, krbtgt password age
- **Computers and groups:** unsupported Windows versions, empty groups, deep or circular nesting

Reports export to HTML, CSV and JSON. A built-in demo directory lets you try every feature without connecting to a domain.

### About the MFA check

On-premises Active Directory does not record MFA. That check reads MFA registration from **Microsoft Entra ID through Microsoft Graph**, which needs an internet connection, an app registration in your tenant, and an admin who can read authentication methods. Every other check runs entirely on your network.

## Buy a license

Every download includes a full **14-day free trial**, with no sign-up. After the trial, auditing a domain (demo data keeps working) needs a license key.

1. **Order:** online checkout is being set up. Until it's live, [open a "License request" issue](../../issues/new?title=License%20request) saying who the license is for (a company or organization name is fine) and how many computers it will run on. **Don't post payment details or private information there:** you'll be sent a secure payment link.
2. **Receive your key:** after payment, your license key is emailed to you, normally within one business day.
3. **Activate:** in the app choose **Help ▸ Enter license key** (or click the license text at the bottom of the window), paste the key (or load the `.lic` file) and click **Activate**.

Each key is issued to one named customer and is used under the terms of [LICENSE.txt](LICENSE.txt).

## ⚠️ Important warnings

- **Only use it on directories you own or are authorized in writing to administer.** Reading or changing a directory without authorization may be illegal.
- **It is read-only by default.** Unlocking, disabling or moving accounts only happens after you switch on change mode and confirm the exact list of objects. **You are responsible for every change you confirm.** Disabling or moving the wrong account can stop people or services from working. Check service accounts and dependencies first, and keep current backups of Active Directory.
- **Findings are guidance, not a guarantee.** The checks can miss problems or flag things that are intentional in your environment (for example accounts used only for cloud sign-ins can look inactive; `lastLogonTimestamp` lags by up to 14 days). A clean report does not mean a directory is secure.
- Changes are written to a local change log (`%APPDATA%\DomainHealthAuditor\actions.log`). It is not a substitute for your own auditing or change control.
- The app checks GitHub for updates once a day (it can be switched off under Help). It only installs updates whose SHA-256 checksum matches the one published here.

## Disclaimer and limitation of liability

THE SOFTWARE IS PROVIDED **"AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY KIND**, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, ACCURACY AND NON-INFRINGEMENT.

TO THE MAXIMUM EXTENT PERMITTED BY LAW, **IN NO EVENT SHALL THE AUTHOR OR COPYRIGHT HOLDER BE LIABLE** FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, INCLUDING ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL OR EXEMPLARY DAMAGES (SUCH AS LOSS OF DATA, ACCESS, SERVICE, BUSINESS OR PROFITS, OR SECURITY INCIDENTS), HOWEVER CAUSED AND UNDER ANY THEORY OF LIABILITY, ARISING FROM OR IN CONNECTION WITH THE SOFTWARE, ITS FINDINGS, OR ANY CHANGE MADE WITH IT, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

You use the software at your own risk and are solely responsible for your directory, the changes you confirm and your compliance with applicable laws and policies. Some jurisdictions do not allow certain exclusions, so some of the above may not apply to you. If this summary and [LICENSE.txt](LICENSE.txt) differ, LICENSE.txt governs.

## Trademarks

Active Directory, Microsoft Entra, Microsoft Graph and Windows are trademarks of the Microsoft group of companies. Domain Health Auditor is an independent product and is not affiliated with, sponsored or endorsed by Microsoft or any other vendor of directory management tools.
