---
title: "Published findings: Krayin and Pelican Panel"
series: secagents
part: 7
written: "2027-01-02"
summary: "Four CVEs in Krayin CRM and one advisory in Pelican Panel went public around New Year."
---

*Last update: 2 January 2027.*

Four CVEs in Krayin CRM and one advisory in Pelican Panel went public around New Year, and I am credited on all five. I keep a running list of reports in [Real findings]({{ '/real-findings/' | relative_url }}), and the earlier three are in [Three Lychee bugs right next to older fixes]({{ '/three-lychee-bugs/' | relative_url }}).

| Project | Issue | ID | Severity (CVSS) | Public since |
|---|---|---|---|---|
| Krayin CRM | Stored XSS in activity attachments | [CVE-2026-163698](https://www.cve.org/CVERecord?id=CVE-2026-163698) | Medium, 5.4 (v3.1), 5.1 (v4.0) | 31 Dec 2026 |
| Krayin CRM | Privilege escalation through user creation | [CVE-2026-163699](https://www.cve.org/CVERecord?id=CVE-2026-163699) | Medium, 6.5 (v3.1), High, 8.5 (v4.0) | 31 Dec 2026 |
| Krayin CRM | Line items of other users' quotes and leads can be changed | [CVE-2026-163735](https://www.cve.org/CVERecord?id=CVE-2026-163735) | High, 7.1 (v3.1 and v4.0) | 1 Jan 2027 |
| Krayin CRM | Contacts of other users can be read through a lead | [CVE-2026-163736](https://www.cve.org/CVERecord?id=CVE-2026-163736) | Medium, 6.5 (v3.1), High, 7.1 (v4.0) | 1 Jan 2027 |
| Pelican Panel | Node auto-deploy exposes the daemon tokens of all nodes | [GHSA-2jvv-97mr-x7fh](https://github.com/pelican/panel/security/advisories/GHSA-2jvv-97mr-x7fh) | High, 8.7 (v3.1) | 1 Jan 2027 |
{: .advisories }

## Krayin CRM

CRM built on Laravel. All four are fixed in 2.2.9. The same release fixes a password reset issue that I also reported, but its CVEs ([CVE-2026-162062](https://www.cve.org/CVERecord?id=CVE-2026-162062), [CVE-2026-160799](https://www.cve.org/CVERecord?id=CVE-2026-160799)) are credited to two other researchers who found it independently.

### Stored XSS in activity attachments

Files attached to an activity were stored on the public disk with no limit on the type. An HTML or SVG file was served from the CRM's own origin, so its script ran in the session of whoever opened the link. 2.2.9 keeps attachments on a private disk and serves them only as downloads.

### Privilege escalation through user creation

A user who manages accounts shouldn't be able to create one that sees more data than they do. `UserController::store()` compared the requested `view_permission` with the user's own, but a missing value passed the check and the database default is `global`. The group ids weren't checked at all, so the new account could also be put into groups its creator doesn't belong to.

### Line items of other users' quotes and leads can be changed

`QuoteRepository::update()` takes the line items from the request by their database id. It compared those ids with the quote's own items only to decide which ones to delete, and then updated every id it was given, including the `quote_id` field. A user who can edit quotes could change the price and quantity of an item in somebody else's quote and move it into their own, and `LeadRepository::update()` did the same with lead products.

### Contacts of other users can be read through a lead

Krayin can limit a user to their own contacts or to those of their group. `LeadRepository` loaded the contact from `person[id]` without that limit, both when creating and when editing a lead. Any contact could be attached to the user's own lead, and the name, emails, phone numbers and organization came back with it (since 2.1.0).

## Pelican Panel

Panel for managing game servers. Affects versions up to 1.0.0, fixed in 1.0.1.

### Node auto-deploy exposes the daemon tokens of all nodes

Auto-deploy looked for any application API key that can read nodes, without filtering by its owner, and if there was none it created one without checking whether the user may grant that permission. API keys also ignore the per-node limits of an admin role. So an admin limited to one node could get a key that reads the daemon token of every node, and those tokens give access to the files and consoles of the servers there.
