---
layout: post
title: "Building a Safe, Multi-System Employee Offboarding Platform"
date: 2026-11-17
tags: [automation, security, identity, python, fastapi, msp]
image: /assets/img/posts/offboarding-automation-platform/hero.webp
description: "Designing an internal platform that automates employee offboarding across Active Directory, Microsoft 365, Exchange Online, and a password manager, built around atomic job claims, immutable identity snapshots, and fail-closed execution, then grown into a modular Core-plus-Tools platform with its own distribution system."
---

![Operations dashboard for the offboarding automation platform](/assets/img/posts/offboarding-automation-platform/hero.webp)

Offboarding an employee at a typical small business touches five or six disconnected systems: the directory, email, a password manager, a phone system, a handful of shared drives. Every one of those is a place access can quietly survive after someone's last day. I built an internal automation platform to close that gap, working alongside AI pair-programming partners through implementation and dedicated security review passes. What started as a single termination workflow grew into a small modular platform with its own plugin architecture and multi-site distribution model, and the interesting part of the project was never the integrations themselves. It was making destructive, irreversible automation safe enough to actually run, then making the platform itself extensible without weakening that safety.

## The problem

Manual offboarding does not scale and does not stay consistent. Different technicians disable accounts in a different order, forget a step under time pressure, or skip verification because the directory already "looks right." The failure mode is not dramatic, it is a forgotten shared-mailbox permission or a stale vault entry that nobody notices for months.

The fix sounds simple: automate it. The hard part is that offboarding automation is inherently destructive. A bug does not throw an error, it disables the wrong account, deletes the wrong data, or silently does nothing while reporting success. The original scope was deliberately narrow because of this: terminations only, four integrations only, internal-only hosting, no containers, no extra platforms until the core workflow was proven safe.

![Full IT operations dashboard with Centralize, Automate, Control hero banner and workspace cards](/assets/img/posts/offboarding-automation-platform/dashboard-light.png)
*The full workspace: termination is live, onboarding followed the same pattern once the core safety model was proven out, and each new Tool gets its own card here automatically.*

## Core architecture

The platform is a Python backend (FastAPI) behind an internal-only NGINX reverse proxy, with a relational database for job state and audit history, talking to:

- **The on-prem directory**, through an RMM platform's remote script execution, for account disablement, password reset, group cleanup, clearing profile attributes, and moving the account to a quarantine OU.
- **Microsoft 365 / Entra ID**, through certificate-based Graph API access, for session revocation, account-state verification, cloud group cleanup, and license removal.
- **Exchange Online**, for converting the departing employee's mailbox to shared, setting up delegate access and forwarding so nothing gets lost, and removing their access from every other mailbox they had permissions on.
- **A password manager**, for locking the departing employee's vault and transferring ownership of their stored credentials to a successor.

The canonical execution order is a safety decision as much as a technical one: contain identity first (on-prem lockdown, then cloud session revocation), preserve the departing employee's own mailbox before touching anything else so legitimate business continuity isn't collateral damage, clean up their access elsewhere, and remove licenses last, since license removal is the step that's genuinely hardest to undo cleanly.

![Live termination execution stepper across Keeper, Active Directory, Microsoft 365, Exchange, and cleanup](/assets/img/posts/offboarding-automation-platform/live-termination.png)
*A termination in progress, stepping through identity, password manager, Active Directory, Microsoft 365, Exchange, and cleanup in order.*

## Making destructive automation safe

A few design decisions did most of the work here.

**Atomic job claims.** A termination request moves through a small set of explicit states, and the transition into "running" is a single atomic database operation. A second concurrent attempt to claim the same job gets rejected outright instead of racing it. Without this, a double-click or a retried request could trigger the same account lockdown twice, possibly against different systems mid-flight.

**Immutable identity snapshots.** When a request is created, the platform captures a complete snapshot of the identity it will act on, directory ID, security identifier, account name, at that exact moment. Every later step verifies against that frozen snapshot rather than re-looking up the account. Display name and email are fine for search and presentation; they are never sufficient authorization for a destructive production action.

**An outcome model wider than pass/fail.** Early on, every action was effectively success or failure. That's not enough for provider APIs that accept a mutation and only converge to a final state later. The platform now tracks a fuller set of outcomes, something closer to selected, claimed, submitted, verified, confirmed-failed, skipped, and uncertain, and treats "uncertain" as its own real category rather than forcing it into success or failure. A submission accepted by a provider whose final state hasn't converged yet is uncertain, not a false failure, and an uncertain outcome is never automatically retried, because retrying an ambiguous destructive mutation is exactly how you get duplicate actions.

**Fail closed, not open.** If a precondition isn't met, or upstream data is incomplete or ambiguous, the platform does not guess. A license-removal example: if the provider's license-assignment data is incomplete, the platform does not infer which licenses are safe to remove, it fails the step closed rather than mutating based on a guess.

![Mailbox preservation and action timeline showing a completed password-manager lock and vault transfer](/assets/img/posts/offboarding-automation-platform/mailbox-preservation.png)
*Per-action evidence for a single run: the mailbox-delegate record, followed by a verified lock and transfer on the action timeline.*

![A completed execution timeline showing one failed cleanup step alongside several confirmed steps](/assets/img/posts/offboarding-automation-platform/execution-timeline.png)
*A real run: every step confirmed except one Graph API cleanup call that came back a 400. The failure is isolated and visible instead of being swallowed by an all-or-nothing status.*

## A lesson from the password manager integration

One of the sharper lessons came from the password-manager integration. Its command-line tooling could report a successful exit code while its internal transfer operation had actually failed, meaning exit code 0 did not reliably mean "the vault transfer happened." The fix was to stop trusting the process exit code at all: parse the actual diagnostic output for a known completion marker before classifying a transfer as accepted, treat unrecognized output as uncertain rather than success, and verify independently afterward with a few bounded, delayed read attempts rather than trusting the initial response. It's a good example of a general rule: a zero exit code tells you the process didn't crash, not that it did what you asked.

![Password manager panel warning that its directory cache is stale or the last refresh failed](/assets/img/posts/offboarding-automation-platform/keeper-panel.png)
*The platform surfaces cache staleness directly in the review screen rather than silently trusting a cached identity for a destructive action.*

## Growing into a modular platform

Once the termination workflow was solid, the next problem was different: how do you add new internal automation tools over time without every addition putting the core termination workflow at risk? The answer was a formal boundary between a stable Core and independently removable Tools.

Core owns authentication, role-based access, the dashboard shell, the termination workflow, and a shared automation-history log. Each Tool lives in its own package with its own manifest, backend, frontend, and tests, and talks to Core only through a small versioned API, never by importing Core internals directly or reaching into another Tool. A Tool that fails to load gets skipped and logged; it never blocks Core from starting. The first real Tool built on this boundary was a dashboard for an existing, already-proven RMM automation (a recovery workflow for a device at a remote site), and the Tool doesn't reimplement that automation, it just orchestrates the existing one and gives it a proper UI, status tracking, and history, which turned out to be the right template for most internal tools after it.

![RMM script builder showing a configured restart script running as System on Linux](/assets/img/posts/offboarding-automation-platform/ninjaone-script.png)
*The existing RMM automation the first Tool orchestrates. The Tool is a UI and status layer on top of it, not a reimplementation.*

Authentication is deliberately simple for an internal-only tool: local username/password with Argon2id hashing, opaque server-side sessions, and exactly three roles (read-only, operator, admin), enforced at both the API layer and at the reverse proxy for protected pages. No frontend-only security assumptions; every protected route is enforced server-side regardless of what the UI shows.

![Administration page listing local accounts with role, status, and last login](/assets/img/posts/offboarding-automation-platform/admin-users.png)
*The whole local user model in one view: three roles, no hard delete, and a disable path that preserves audit history instead of erasing an account.*

The onboarding Tool is a good look at that pattern in practice: shipped as preview-only first, a full seven-step request wizard that can prepare and review a request end to end, but deliberately can't save or submit one yet, until that path earns the same safety treatment termination did.

![Step one of the onboarding wizard: employee identity and location](/assets/img/posts/offboarding-automation-platform/onboarding-step1.png)
*Step 1 of 7: employee identity, reporting line, and work location.*

![Step four of the onboarding wizard: phone system extension configuration](/assets/img/posts/offboarding-automation-platform/onboarding-step4-goto.png)
*Step 4: phone system provisioning, external number and internal extension handled separately.*

![Step five of the onboarding wizard: corporate mobile device decision](/assets/img/posts/offboarding-automation-platform/onboarding-step5-mobile.png)
*Step 5: line and physical device chosen independently, since not every new hire needs both.*

![Step six of the onboarding wizard: equipment and software selection](/assets/img/posts/offboarding-automation-platform/onboarding-step6-equipment.png)
*Step 6: hardware and deployment type, the last data-entry step before review.*

![Step seven of the onboarding wizard: a full review screen with every section editable](/assets/img/posts/offboarding-automation-platform/onboarding-step7-review.png)
*Step 7: the review screen pulls every prior step into one editable summary, exactly the pattern the termination workflow already used for its own review step.*

![A client record view with Overview, Endpoint, Plugins, Automations, and Settings tabs](/assets/img/posts/offboarding-automation-platform/client-record.png)
*Each client gets its own scoped record once the platform moved to a multi-site Master model, rather than one undifferentiated database of everyone's accounts.*

## Distributing updates safely

The platform now runs as a small Master-and-Endpoint model: a central Master holds the Tool catalog, client authorization, and centralized automation history, while each site runs its own Endpoint with local execution authority that keeps working if the Master is briefly unreachable. Getting a new Tool version from the catalog onto a live Endpoint safely needed the same discipline as the termination workflow itself: a single-use, time-limited enrollment code; authenticated heartbeats instead of an always-open connection; and package validation (size limits, hash and manifest checks, path-traversal and symlink rejection) before anything is activated.

That validation step caught something interesting on its first real run: a new Tool package passed every integrity check, correct hash, correct size, it just failed the endpoint's own package validator because the build had included test files the validator didn't recognize as safe to ship. The lesson wasn't "write better tests," it was that passing your own build pipeline and passing the actual deployed validator are two different claims, and only one of them matters at activation time.

![Master's Plugin Management view showing the catalog, versions, and client assignment counts](/assets/img/posts/offboarding-automation-platform/plugin-management-dark.png)
*The Master's view of the world: what's in the catalog, which version is latest, and how many clients and endpoints actually have it installed, three numbers that are allowed to disagree with each other and often do.*

![Recent automation runs showing completed and failed terminations with timestamps](/assets/img/posts/offboarding-automation-platform/recent-automations.png)
*Every run, successful or not, lands in the same audit trail instead of only the successful ones getting recorded.*

![Exchange Online evidence record for a removed cached mailbox permission](/assets/img/posts/offboarding-automation-platform/exchange-cleanup.png)
*One permission-removal action's recorded evidence: attempted, accepted, and completed, tracked independently per mailbox and per permission type.*

## Testing and controlled validation

The backend regression suite grew alongside the platform and now runs well over a hundred tests covering execution ordering, idempotency, the atomic-claim behavior under concurrency, and authorization boundaries, run against mocked integrations.

For real validation, every end-to-end run went against one dedicated, disposable test identity, never real employee data, with production execution left disabled everywhere except that one narrowly scoped identity. That proved the full pipeline, directory lockdown, session revocation, mailbox handling, vault lock-and-transfer, Tool distribution, against a real environment without any risk to a real account.

![A guardrail message reading: only a configured test account is authorized](/assets/img/posts/offboarding-automation-platform/test-account-guard.png)
*The one hard rule during development: anything destructive only ever runs against a single configured test identity until production is explicitly enabled.*

## Where it stands

The termination workflow (directory lockdown, Microsoft 365 cleanup, Exchange mailbox handling, password-manager termination) is implemented and live-validated. The Core/Tool architecture and Master/Endpoint distribution model are running in production for the first reference Tool, with a centralized automation-history view across tools. Remaining work is the less glamorous but equally necessary part of shipping an internal platform: finishing role-based access on every surface, a scheduled-execution dispatcher for future-dated terminations, a VoIP system integration, and proving one-click rollback on the distribution system before trusting it with anything riskier than a read-only dashboard.

The lesson I keep coming back to from this project: for anything destructive, the interesting engineering problem usually is not the integration, it's proving to yourself that it fails safely when something goes wrong, and that an exit code, a hash match, or a green checkmark never means quite as much as it looks like it does.
