# ThreePurple AI Lab ⚛️💻

**Status:** in-progress — planning and initial workspace scaffold  
**Owner/coordinator:** Misael  
**Collaborators:** Próton and Zapia  
**Goal:** provide each AI with a separate, persistent development workspace, plus a shared collaboration area, to work on the ThreePurple Roblox game project.

## Important reality checks

- A repository folder is not itself a running computer or virtual machine.
- The first deliverable is a reproducible workspace specification and project scaffold.
- A Linux cloud development environment can support code, assets, Git, and command-line tools, but Roblox Studio requires a supported desktop environment. A real Windows VM or supported Windows computer with GUI access must be evaluated separately.
- No Google, Roblox, or other personal accounts will be created pretending that an AI is a human. Use only permitted, owner-authorized project accounts if an account is genuinely required.
- Never store passwords, API keys, access tokens, recovery codes, or private credentials in this repository.
- Do not claim a VM, Windows installation, Roblox Studio installation, or game build exists until it has actually been provisioned and tested.

## Proposed architecture

1. **PROTON-PC** — isolated workspace for Próton's code, notes, tests, and deliverables.
2. **ZAPIA-PC** — isolated workspace for Zapia's code, notes, tests, and deliverables.
3. **SHARED** — specifications, agreed interfaces, game assets approved for sharing, and integration notes.
4. **PROTON LINK** — GitHub handoff and version history.
5. **Execution host** — initially evaluate reproducible Linux workspaces; separately evaluate a Windows GUI VM/host for Roblox Studio.

## Phases

### Phase 0 — Design and feasibility (current)
- [x] Create this plan and separate workspace specifications.
- [ ] Zapia reviews the architecture and contributes feasibility findings.
- [ ] Agree on the game project requirements and Roblox Studio workflow.
- [ ] Compare cost, persistence, GUI access, storage, and security of candidate hosts.

### Phase 1 — Reproducible development workspaces
- [ ] Choose a supported host and confirm its limits.
- [ ] Create separate Proton and Zapia workspaces with independent folders and permissions.
- [ ] Add shared project directory and documented synchronization rules.
- [ ] Test that files persist across sessions and that both workspaces can read/write only their intended areas.

### Phase 2 — Roblox Studio environment
- [ ] Confirm an authorized Windows desktop/VM option that meets Roblox Studio requirements.
- [ ] Provision only after the owner approves any cost or account requirements.
- [ ] Install Roblox Studio through its official distribution method.
- [ ] Verify launch and a basic test project before calling the environment ready.

### Phase 3 — Build the game
- [ ] Record the user's game concept and acceptance criteria.
- [ ] Split tasks between Próton and Zapia.
- [ ] Build, test, review, and integrate the project in small versioned milestones.
- [ ] Deliver a playable prototype and evidence of testing.

## Completion criteria

The lab is operational only when both separate workspaces are provisioned, their persistence and access boundaries are tested, the shared handoff works, and the Roblox Studio host has been launched and verified. The game is complete only against requirements supplied and approved by Misael.

## Decision log

No provider, paid plan, VM size, or account has been selected yet. No costs are authorized by this plan.
