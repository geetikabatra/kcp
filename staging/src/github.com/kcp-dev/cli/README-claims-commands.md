# KCP Claims Command: Accept & Reject

## Overview

The `kubectl kcp claims` command lets you manage permission claims for APIBindings. When an APIExport requests access to resources in your workspace (like secrets or configmaps), you can **accept** or **reject** these permission claims.

---

## Plain English Steps

### Accept a Permission Claim

1. **User runs the command** with the APIBinding name and resource
2. **CLI loads kubeconfig** and connects to the KCP server
3. **CLI fetches the APIBinding** from your current workspace
4. **CLI reads export claims** (what the APIExport is requesting)
5. **CLI finds the matching claim** by resource.group (e.g., `secrets` or `configmaps`)
6. **CLI sets the claim state to "Accepted"** in the APIBinding spec
7. **CLI updates the APIBinding** via the Kubernetes API
8. **Success message** confirms the claim was accepted

### Reject a Permission Claim

1. **User runs the command** with the APIBinding name and resource
2. **CLI loads kubeconfig** and connects to the KCP server
3. **CLI fetches the APIBinding** from your current workspace
4. **CLI reads export claims** (what the APIExport is requesting)
5. **CLI finds the matching claim** by resource.group
6. **CLI sets the claim state to "Rejected"** in the APIBinding spec
7. **CLI updates the APIBinding** via the Kubernetes API
8. **Success message** confirms the claim was rejected

---

## Usage Examples

```bash
# Accept a specific claim (e.g., secrets from core API group)
kubectl kcp claims accept apibinding my-binding secrets

# Accept a claim from a specific API group (format: resource.group)
kubectl kcp claims accept apibinding my-binding deployments.apps

# Accept ALL claims for an APIBinding
kubectl kcp claims accept apibinding my-binding --all

# Reject a specific claim
kubectl kcp claims reject apibinding my-binding configmaps

# Reject ALL claims for an APIBinding
kubectl kcp claims reject apibinding my-binding --all

# View current claims status
kubectl kcp claims get apibinding my-binding
```

---

## The Blue Jackal Memory Palace 🐺

*Based on the classic Panchatantra story, adapted for Jim Kwik's memory palace technique*

### The Story

A jackal wandered into a village and fell into a vat of **blue dye**. When he emerged, he was transformed – no animal recognized him. He declared himself king of the forest, and all animals **accepted** his authority. But one night, hearing his fellow jackals howl, he couldn't resist howling back. The animals recognized his true voice and **rejected** him, chasing him away.

### Memory Palace: Navigate the KCP Claims Code

Imagine walking through a forest where this story unfolds. Each location holds a code concept.

---

#### 🏚️ **The Village Entrance** → `kubectlKcp.go`

> *The jackal enters the village (user runs the command)*

Just as the jackal enters the village, commands enter through `KubectlKcpCommand()`. The root command registration happens here at the main entrance.

**Remember:** "Entry point = Village entrance where the journey begins"

---

#### 💙 **The Blue Dye Vat** → `cmd/cmd.go`

> *The jackal falls into the vat and transforms*

The command tree transforms here. Raw arguments become structured commands:
- `claims` (parent) - The vat itself
- `accept` - Blue dye (approval, positive)
- `reject` - Ejection from vat (denial, negative)
- `get` - Looking at reflection (view status)

**Remember:** "Command transformation happens in the transforming vat"

---

#### 👑 **The Forest Throne** → `accept.go`

> *The blue jackal is crowned king – animals ACCEPT him*

The `AcceptClaimOptions` struct sits on the throne:
1. `Complete()` - The jackal completes his disguise
2. `Validate()` - Animals validate his royal appearance
3. `Run()` - The coronation ceremony begins
   - Get the APIBinding (find the kingdom)
   - Find the claim (identify the territory)
   - Set state to **"Accepted"** (crown the king)
   - Update (announce to the kingdom)

**Remember:** "Acceptance = Coronation on the throne"

---

#### 🌙 **The Moonlit Night** → `reject.go`

> *The jackal howls, revealing his true nature – animals REJECT him*

The `RejectClaimOptions` mirrors the throne scene but in darkness:
1. `Complete()` - Night falls, preparations are made
2. `Validate()` - Animals hear something suspicious
3. `Run()` - The rejection unfolds
   - Get the APIBinding (locate the imposter)
   - Find the claim (identify the howl)
   - Set state to **"Rejected"** (cast out the deceiver)
   - Update (spread the word)

**Remember:** "Rejection = Moonlit revelation and exile"

---

#### 🏛️ **The Ancient Temple** → `helpers/apis/apis/`

> *Where the forest's ancient wisdom is kept*

The version abstraction layer (`APIBinding` interface) lives here like sacred texts:
- `apibinding.go` - The temple entrance (interface)
- `apibinding_v1alpha1.go` - Old scriptures (v1alpha1)
- `apibinding_v1alpha2.go` - New scriptures (v1alpha2)

**Remember:** "Temple holds version wisdom"

---

### Quick Reference Mnemonic: "VATE"

| Letter | Location | Code File | Action |
|--------|----------|-----------|--------|
| **V** | Village entrance | `kubectlKcp.go` | Command entry |
| **A** | Accept on throne | `accept.go` | Accept claims |
| **T** | Temple of wisdom | `helpers/apis/` | Version layer |
| **E** | Exit in moonlight | `reject.go` | Reject claims |

---

### The Key Data Flow (Jackal's Journey)

```
User Command (Jackal enters village)
        │
        ▼
    cmd/cmd.go (Falls into the vat)
        │
        ▼
    ┌───┴───┐
    │       │
    ▼       ▼
accept.go  reject.go
(Crowned)  (Exiled)
    │       │
    └───┬───┘
        │
        ▼
    APIBinding Interface (Temple wisdom)
        │
        ▼
    v1alpha1 / v1alpha2 (Ancient scrolls)
        │
        ▼
    Kubernetes API (The kingdom updates)
```

---

## File Locations

| Component | Path |
|-----------|------|
| Root command | `cmd/kubectl-kcp/cmd/kubectlKcp.go` |
| Claims cmd tree | `pkg/claims/cmd/cmd.go` |
| Accept logic | `pkg/claims/plugin/accept.go` |
| Reject logic | `pkg/claims/plugin/reject.go` |
| Get claims logic | `pkg/claims/plugin/claims.go` |
| API helpers | `pkg/helpers/apis/apis/` |

---

## Summary

The Blue Jackal story helps you remember:

- **🏚️ Village = Entry** (root command registration)
- **💙 Blue Vat = Transformation** (command parsing/wiring)
- **👑 Throne = Accept** (positive permission grant)
- **🌙 Moonlight = Reject** (permission denial)
- **🏛️ Temple = Helpers** (version abstraction)

*"The jackal who was ACCEPTED as king was later REJECTED when his true nature was revealed – just like permission claims can change state!"*
