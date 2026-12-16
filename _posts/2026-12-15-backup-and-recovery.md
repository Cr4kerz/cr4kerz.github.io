---
title: "Backups Are Only the Start: A Recovery Checklist"
date: 2026-12-15 12:10:00 -0500
categories: [Defense, Resilience]
tags: [backups, recovery, ransomware]
description: Make backups useful by planning and testing how to restore them.
---

A successful backup job is reassuring, but recovery is the outcome that matters. A practical plan identifies what must return, how quickly, and who can restore it.

## Decide what matters

List important files, systems, configuration, and account recovery materials. Identify dependencies: restoring a database may also require application configuration, encryption keys, and a working identity service. Set a reasonable target for acceptable data loss and restoration time for each priority.

## Keep independent copies

A common starting point is the 3-2-1 approach: three copies of data, on two different types of media, with one copy off-site. Adapt it to your environment and threats. Keep at least one copy offline or otherwise isolated from routine administrative access, and consider immutable storage where available. A synchronized folder alone may also synchronize deletion or corruption.

Encrypt sensitive backups, restrict access, and keep recovery keys available to authorized people separately from the systems being backed up. Monitor backup failures and address them promptly.

## Practice the restore

Choose a small, representative restore and test it in an isolated or otherwise safe environment. Verify that files open, permissions and dependencies work, and the restored data is sufficiently recent. Record the time taken, the steps and credentials required, and any surprises. Repeat periodically and after major changes.

## After an incident

Before reconnecting restored systems, coordinate with responders to understand the scope of the incident and remove the cause. Select a known-good recovery point and verify the restored environment. Retain relevant evidence under your incident procedures.

## Further reading

- [CISA: Back up business data](https://www.cisa.gov/secure-our-world/back-business-data)
