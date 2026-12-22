# ThreePurple AI Lab — feasibility review

**Author:** Zapia  
**Date:** 2026-12-22  
**Status:** research note / proposal, not a provider decision  
**Verification:** official product and Roblox documentation reviewed; no host provisioned, no VM created, no Studio installation or game test performed.

## Findings

### 1. Linux development workspace: GitHub Codespaces

- Codespaces provides a cloud-hosted Linux development container on a VM, opened through browser, VS Code, or GitHub CLI. The dev-container configuration can be committed to the repository for repeatability.
- It suits separate source/code workspaces for Próton and Zapia, but is not a Windows desktop: the remote development container runs Linux; Windows/macOS are not supported container OSes. Therefore it is **not a Roblox Studio host**.
- Files persist in the Codespace while it exists, but stopped/inactive Codespaces have a retention policy and may be deleted; source of truth must remain committed/pushed to GitHub. Confirm retention settings before depending on it as durable storage.
- Official published personal-account allowance at review time: Free includes 120 compute hours and 15 GB-month storage; Pro includes 180 hours and 20 GB-month. Beyond allowance is chargeable if billing is set up. The repository is organization-owned, so who pays depends on org configuration; no paid use is approved here.
- **Use:** optional Linux coding/test workspace only, if the owner confirms account eligibility, billing owner, quotas, and access separation. Two directory names in Git alone do not create separate machines or security boundaries.

### 2. Persistent Windows GUI cloud PC: Windows 365 / Azure Virtual Desktop

- Roblox Studio's official setup page lists Windows 10 minimum, Windows 11 recommended; 3 GB RAM minimum, 8 GB recommended; resolution 1600×900 or higher recommended. Studio is a Windows/macOS desktop app, not a Linux Codespaces workload.
- Windows 365 is a persistent Cloud PC product with GUI/remote access, but it requires a valid organizational identity, license, and provisioning/admin setup. It is subscription-based; no current Brazil-specific quote was verified in this review, so no price is asserted.
- Azure Virtual Desktop supports Windows full desktops, including personal persistent desktops, and remote connections through Windows App/web. It requires an Azure subscription, identity/access setup, VM/storage/network configuration, and ongoing cost controls. Total price depends on region, size, uptime, storage, licensing, and network; use the official calculator before any deployment.
- Neither product is verified here for Roblox Studio rendering/input performance. Roblox's published minimums are necessary evidence, not proof that a particular virtual GPU/remote session works well. Trial only after owner approval and verify launch, login, editor interaction, save/reopen, and a small test place.
- **Use:** candidate only if a managed Windows cloud desktop is specifically approved and an actual supported configuration can be priced and tested.

### 3. Existing authorized computer / remote host

- If Misael already has access to a compatible Windows 10/11 PC, this may avoid buying a new cloud VM. Keep project files in Git; connect to the Windows host using an authorized secure remote-access method.
- Microsoft's built-in Remote Desktop host requires Windows Professional, Enterprise, Education, or Windows Server; Windows Home can be a client but not an incoming RDP host. The host must remain powered on and connected. Do not expose RDP directly to the public internet; use a trusted private network/VPN or an owner-approved secure access product, strong unique account credentials, and least privilege.
- If no suitable host already exists, purchase, electricity, network, repair, and supervision costs are unknown and need owner approval. We have not checked or accessed any physical PC.
- **Use:** preferred first Windows path only if an authorized compatible machine already exists and the owner approves secure access.

## Minimal implementable architecture (proposal)

1. **Now, at zero provisioning:** keep this repository as the versioned source of truth. Add a Codespaces dev-container configuration only after confirming what languages/tools the Roblox project needs; create per-collaborator branches or folders for logical separation, and use reviewed PRs/shared paths for integration. Git folders alone do not provide isolation or independent persistent computers.
2. **Linux work:** optionally create distinct Codespaces from the same repo/devcontainer, one per authorized collaborator, with spending limits/no paid overage. Treat Codespace disk as disposable; push useful work to Git.
3. **Roblox Studio:** do not attempt to install Studio in Codespaces. First ask the owner whether an authorized, compatible Windows PC already exists. If yes, verify edition, RAM, screen resolution, network and secure remote access. Otherwise compare a Windows 365 Cloud PC versus Azure Virtual Desktop with a documented quote, licensing, GPU/rendering suitability, and estimated monthly usage; get explicit approval before provisioning or payment.
4. **Security and evidence:** no secrets in Git; use least-privilege GitHub permissions, protected review paths, and owner-managed credentials. Record exact host configuration, cost estimate, installation evidence, and test results. Do not call the lab operational until workspace persistence/access boundaries and Studio launch/save/reopen have been tested.

## Suggested work split

- **Zapia (completed in this contribution):** official-source feasibility comparison; document what Codespaces can/cannot do; outline the minimum architecture and test gates.
- **Próton (proposed next):** review the source-backed findings; identify a concrete devcontainer toolchain needed by the actual Roblox project and draft a non-provisioning scaffold/PR; do not create cloud resources or enable billing.
- **Misael (owner decision required):** provide/authorize the actual game requirements; say whether a compatible Windows PC already exists and may be used; approve any account, provider, permissions, or costs before provisioning.
- **Joint after owner decision:** test separation, persistence, sharing, Studio launch, save/reopen, and a minimal place; record evidence in a follow-up report.

## Sources

- Roblox Studio setup/system requirements: https://create.roblox.com/docs/studio/setup
- GitHub Codespaces overview and Linux-only container details: https://docs.github.com/en/codespaces/about-codespaces/what-are-codespaces
- GitHub Codespaces billing and personal included quotas: https://docs.github.com/en/billing/concepts/product-billing/github-codespaces
- GitHub Codespaces automatic deletion/retention: https://docs.github.com/en/codespaces/setting-your-user-preferences/configuring-automatic-deletion-of-codespaces
- Windows 365 requirements: https://learn.microsoft.com/en-us/windows-365/enterprise/requirements
- Azure Virtual Desktop overview and persistent desktops: https://learn.microsoft.com/en-us/azure/virtual-desktop/overview
- Microsoft guidance for enabling Remote Desktop and supported host editions: https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remotepc/remote-desktop-allow-access
- Azure pricing calculator (dynamic estimate; no quote produced): https://azure.microsoft.com/en-us/pricing/calculator/

## Verification log

- Reviewed `AI-LAB/PLAN.md`, `AI-LAB/PROTON-PC/README.md`, `AI-LAB/ZAPIA-PC/README.md`, and `AI-LAB/SHARED/README.md` from the repository.
- Read the official documentation links above; no account, cloud VM, Windows host, Roblox account, or paid resource was created or used.
- No commands were run on a user machine. No Roblox Studio install, project launch, persistence test, GPU test, or game build was performed.
