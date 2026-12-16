---
title: "A Practical First Pass for Suspicious Email"
date: 2026-12-15 12:00:00 -0500
categories: [Defense, Security Operations]
tags: [phishing, email, incident-response]
description: A calm, repeatable checklist for assessing a suspicious message.
---

A suspicious message is a signal to investigate, not proof of compromise. This checklist helps you preserve context, avoid interacting with the message, and decide when to escalate. Follow your organization’s incident process if one exists.

## Start safely

Do not click links, open attachments, reply, or call a number supplied in the message. If you already interacted with it, report that promptly; the response may depend on what happened. Keep the message available for your security team and use your mail client’s reporting function.

## Look for context and inconsistencies

- Was the request expected, and does it match the sender’s usual work? Urgency, secrecy, payment changes, and requests for credentials warrant independent verification.
- Check the full sender address and reply-to address. A familiar display name alone is not identity. A plausible address alone is not proof either.
- Inspect link destinations without opening them, using your mail client’s preview when safe. Look for unexpected domains and misleading subdomains. Do not paste sensitive links into public scanning services.
- Treat unexpected attachments as untrusted. A file extension or familiar logo does not establish safety.

Verify a request through a known channel you locate independently, such as an established directory or existing conversation. Do not use contact details supplied by the suspect message.

## Escalate with useful evidence

Record when the message arrived, which mailbox received it, what action was requested, and whether anyone clicked, opened, entered credentials, or approved an authentication prompt. Preserve the original message and headers according to your organization’s procedures. Share them only with authorized responders; they can contain personal information.

If credentials were submitted, use a trusted path to change them and alert the security team. If a prompt was approved or a file was opened, tell responders so they can assess sessions and devices. Avoid promising that one action alone resolves the incident.

## Further reading

- [CISA: Recognize and report phishing](https://www.cisa.gov/secure-our-world/recognize-and-report-phishing)
