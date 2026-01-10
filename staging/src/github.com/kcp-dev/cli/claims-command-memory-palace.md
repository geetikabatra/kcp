# KCP CLI Claims Command - Memory Palace

## Directory Structure (The Building)

```
staging/src/github.com/kcp-dev/cli/
├── cmd/kubectl-kcp/cmd/
│   └── kubectlKcp.go          # ENTRANCE - Root command registration
├── pkg/
│   ├── base/
│   │   └── options.go         # FOUNDATION - Common options (kubeconfig, etc.)
│   ├── claims/
│   │   ├── cmd/
│   │   │   └── cmd.go         # LOBBY - Subcommand wiring (get/accept/reject)
│   │   └── plugin/
│   │       ├── claims.go      # ROOM 1 - Get claims logic
│   │       ├── accept.go      # ROOM 2 - Accept claims logic
│   │       └── reject.go      # ROOM 3 - Reject claims logic
│   └── helpers/apis/apis/
│       ├── apibinding.go      # BASEMENT - Interface definition
│       ├── apibinding_v1alpha1.go  # BASEMENT-LEFT - v1alpha1 implementation
│       └── apibinding_v1alpha2.go  # BASEMENT-RIGHT - v1alpha2 implementation
```

## Code Flow (The Journey)

### 1. ENTRANCE: kubectlKcp.go (Line 80-81)
```
User runs: kubectl kcp claims ...
                    │
                    ▼
┌─────────────────────────────────────────┐
│ KubectlKcpCommand()                     │
│   claimsCmd := claimscmd.New(streams)   │
│   root.AddCommand(claimsCmd)            │
└─────────────────────────────────────────┘
```

### 2. LOBBY: claims/cmd/cmd.go
```
claimscmd.New(streams)
        │
        ▼
┌──────────────────────────────────────────────────────┐
│ Creates cobra.Command tree:                          │
│                                                      │
│   claims (parent)                                    │
│     ├── get                                          │
│     │     └── apibinding [name]     → claims.go      │
│     ├── accept                                       │
│     │     └── apibinding <name> <resource.group>     │
│     │                               → accept.go      │
│     └── reject                                       │
│           └── apibinding <name> <resource.group>     │
│                                     → reject.go      │
└──────────────────────────────────────────────────────┘
```

### 3. FOUNDATION: base/options.go
```
All commands embed base.Options which provides:
┌─────────────────────────────────────────┐
│ - Kubeconfig loading                    │
│ - ClientConfig creation                 │
│ - IOStreams (stdin/stdout/stderr)       │
│ - kubectl override flags                │
└─────────────────────────────────────────┘
```

### 4. ROOMS: Plugin Execution Pattern
Each command follows the same pattern:

```
┌─────────────────────────────────────────────────────────┐
│  1. Complete(args)   - Parse arguments                  │
│         │                                               │
│         ▼                                               │
│  2. Validate()       - Check required fields            │
│         │                                               │
│         ▼                                               │
│  3. Run(ctx)         - Execute the action               │
│         │                                               │
│         ├── Get ClientConfig                            │
│         ├── Parse cluster URL                           │
│         ├── Detect preferred API version (v1alpha1/2)   │
│         ├── Create KCP cluster client                   │
│         ├── Get/modify APIBinding                       │
│         └── Print output                                │
└─────────────────────────────────────────────────────────┘
```

### 5. BASEMENT: Helper Abstraction Layer

```
┌─────────────────────────────────────────────────────────┐
│                    APIBinding Interface                 │
│  (apibinding.go)                                        │
│  ┌───────────────────────────────────────────────────┐  │
│  │ Name() string                                     │  │
│  │ Refresh(ctx, client) error                        │  │
│  │ Create(ctx, client) error                         │  │
│  │ Update(ctx, client) error                         │  │
│  │ SetPermissionClaims(claims) error                 │  │
│  │ GetPermissionClaims() []AcceptablePermissionClaim │  │
│  │ GetExportPermissionClaims() []PermissionClaim     │  │
│  │ IsBound() bool                                    │  │
│  └───────────────────────────────────────────────────┘  │
│                          │                              │
│            ┌─────────────┴─────────────┐                │
│            ▼                           ▼                │
│  ┌─────────────────┐         ┌─────────────────┐        │
│  │ apiBindingV1α1  │         │ apiBindingV1α2  │        │
│  │ (v1alpha1.go)   │         │ (v1alpha2.go)   │        │
│  └─────────────────┘         └─────────────────┘        │
└─────────────────────────────────────────────────────────┘
```

## Accept/Reject Flow (The Action)

```
User: kubectl kcp claims accept apibinding my-binding secrets
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────┐
│ 1. Get APIBinding "my-binding" from current workspace   │
└─────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────┐
│ 2. Read ExportPermissionClaims (what APIExport wants)   │
│    Read current PermissionClaims (what user decided)    │
└─────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────┐
│ 3. Find claim matching "secrets" in export claims       │
└─────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────┐
│ 4. Update/Add claim with State: "Accepted"              │
│    (or "Rejected" for reject command)                   │
└─────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────┐
│ 5. Update APIBinding via Kubernetes API                 │
└─────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────┐
│ 6. Print success message                                │
└─────────────────────────────────────────────────────────┘
```

## Key Data Structures (The Artifacts)

```
APIExport (Provider side)
└── spec.permissionClaims[]         # What provider wants access to
    └── PermissionClaim
        ├── group: ""               # API group (empty = core)
        ├── resource: "secrets"     # Resource name
        ├── verbs: ["get","list"]   # Allowed operations
        └── identityHash: "abc123"  # Unique identity

APIBinding (Consumer side)
├── spec.permissionClaims[]         # User's decisions
│   └── AcceptablePermissionClaim
│       ├── (PermissionClaim fields)
│       ├── selector.matchAll: true # Scope of access
│       └── state: "Accepted"       # ← THE KEY FIELD
│
└── status.exportPermissionClaims[] # Copied from APIExport
    └── PermissionClaim             # (read-only, for reference)
```

## Mnemonic: "CAVE" Pattern

- **C**md.go - Command tree (lobby)
- **A**ccept.go/claims.go - Action logic (rooms)
- **V**ersion helpers - v1alpha1/v1alpha2 (basement)
- **E**ntry point - kubectlKcp.go (entrance)

## Argument Relationship: `<apibinding_name>` and `<resource.group>`

### The Command Structure
```
kubectl kcp claims accept apibinding <apibinding_name> <resource.group>
                                     └──────┬───────┘ └──────┬───────┘
                                            │                │
                                      "WHERE to look"   "WHAT to accept"
```

### Conceptual Relationship (The Lock and Key)

Think of it as a **filing cabinet** analogy:

```
┌─────────────────────────────────────────────────────────────────────┐
│                         WORKSPACE (Office)                          │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │              APIBinding: "my-binding"  ← <apibinding_name>    │  │
│  │              (The Filing Cabinet)                             │  │
│  │  ┌─────────────────────────────────────────────────────────┐  │  │
│  │  │  Permission Claims (The Folders inside)                 │  │  │
│  │  │                                                         │  │  │
│  │  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │  │  │
│  │  │  │ secrets.    │  │ configmaps. │  │ pods.       │     │  │  │
│  │  │  │ (core)      │  │ (core)      │  │ (core)      │     │  │  │
│  │  │  │ Accepted ✓  │  │ Rejected ✗  │  │ Pending ?   │     │  │  │
│  │  │  └─────────────┘  └─────────────┘  └─────────────┘     │  │  │
│  │  │        ↑                                                │  │  │
│  │  │        └── <resource.group> identifies THIS folder      │  │  │
│  │  └─────────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### How `<resource.group>` is Parsed

```
<resource.group> format examples:

  secrets           → resource="secrets",    group=""        (core API)
  secrets.          → resource="secrets",    group=""        (explicit core)
  deployments.apps  → resource="deployments" group="apps"
  jobs.batch        → resource="jobs",       group="batch"

Code in accept.go:parseGroupResource():
┌──────────────────────────────────────────────────────────┐
│  func parseGroupResource(gr string) schema.GroupResource │
│      parts := strings.SplitN(gr, ".", 2)                 │
│      if len(parts) == 1:                                 │
│          return {Resource: parts[0]}      // core group  │
│      return {Resource: parts[0], Group: parts[1]}        │
└──────────────────────────────────────────────────────────┘
```

### Implicit vs Explicit: The Blue Jackal Story (Neelakantha)

#### The Panchatantra Tale

```
┌─────────────────────────────────────────────────────────────────────┐
│                     THE BLUE JACKAL                                 │
│                                                                     │
│  A jackal fell into a vat of BLUE DYE and emerged transformed.     │
│                                                                     │
│     BEFORE (Implicit)              AFTER (Explicit)                 │
│     ══════════════════             ═════════════════                │
│                                                                     │
│        🦊                              🔵                            │
│     "I am a jackal"                "I am BLUE"                      │
│     (but you can't                 (everyone can                    │
│      see it written)                see the mark)                   │
│                                                                     │
│  The animals couldn't tell what he was - jackal or divine being.   │
│  His TRUE NATURE (jackal) was IMPLICIT - hidden, assumed.          │
│  His BLUE COLOR was EXPLICIT - visible, declared.                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### Connecting to `<resource.group>`

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  THE JACKAL = "secrets" resource                                    │
│  THE FOREST = Kubernetes API groups                                 │
│  THE BLUE DYE = The trailing DOT "."                                │
│                                                                     │
│  ═══════════════════════════════════════════════════════════════    │
│                                                                     │
│  IMPLICIT: "secrets" (Jackal without dye)                           │
│  ─────────────────────────────────────────                          │
│                                                                     │
│     🦊 "secrets"                                                    │
│         │                                                           │
│         │  No visible mark (no dot)                                 │
│         │  System ASSUMES: "You must be from core forest"           │
│         │                                                           │
│         ▼                                                           │
│     Group = "" (core) ← assumed by default                          │
│                                                                     │
│     Like the jackal's true nature - it's THERE,                     │
│     but not explicitly stated. The system guesses.                  │
│                                                                     │
│  ═══════════════════════════════════════════════════════════════    │
│                                                                     │
│  EXPLICIT: "secrets." (Jackal WITH blue dye)                        │
│  ───────────────────────────────────────────                        │
│                                                                     │
│     🔵 "secrets."                                                   │
│              ↑                                                      │
│              └── THE DOT IS THE BLUE DYE!                           │
│         │        Visible mark that DECLARES identity                │
│         │                                                           │
│         ▼                                                           │
│     Group = "" (core) ← explicitly declared                         │
│                                                                     │
│     Like the blue color - everyone can SEE the mark.                │
│     No guessing needed. Identity is STATED.                         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### The Three Characters in the Forest

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  🦊 "secrets"              Unmarked jackal in the forest            │
│                            "Where are you from?"                    │
│                            "Hmm, no mark... must be LOCAL (core)"   │
│                            IMPLICIT - system assumes                │
│                                                                     │
│  🔵 "secrets."             Blue-marked jackal                       │
│                            "Where are you from?"                    │
│                            "I see the mark - you're LOCAL (core)"   │
│                            EXPLICIT - identity declared             │
│                                                                     │
│  🦁 "deployments.apps"     Lion with "apps" mark                    │
│                            "Where are you from?"                    │
│                            "I see 'apps' mark - you're from APPS"   │
│                            EXPLICIT - different territory           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### The Howl Moment (When Truth Reveals)

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  In the story, when jackals howled at night, the blue jackal        │
│  couldn't resist howling back - REVEALING his true nature.          │
│                                                                     │
│  In code, both paths lead to the SAME truth:                        │
│                                                                     │
│     "secrets"     →  🦊  →  howls  →  Group: ""                     │
│     "secrets."    →  🔵  →  howls  →  Group: ""                     │
│                                                                     │
│  The DESTINATION is the same.                                       │
│  The JOURNEY differs (assumed vs declared).                         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### Code as Story

```
func parseGroupResource(gr string) {

    // The gatekeeper looks at the animal entering the forest
    parts := strings.SplitN(gr, ".", 2)

    if len(parts) == 1 {
        // 🦊 Unmarked jackal: "secrets"
        // "No mark? You must be from here (core)."
        return GroupResource{
            Resource: parts[0],  // "secrets"
            Group:    "",        // IMPLICIT: assumed core
        }
    }

    // 🔵 Marked animal: "secrets." or "deployments.apps"
    // "I see your mark, I know where you're from."
    return GroupResource{
        Resource: parts[0],  // "secrets" or "deployments"
        Group:    parts[1],  // EXPLICIT: "" or "apps"
    }
}
```

#### Memory Palace: The Forest Gate

```
                    🚪 FOREST GATE
                        │
            ┌───────────┴───────────┐
            │                       │
            ▼                       ▼
    ┌───────────────┐       ┌───────────────┐
    │ NO MARK (🦊)  │       │ HAS MARK (🔵) │
    │               │       │               │
    │ "secrets"     │       │ "secrets."    │
    │               │       │ "deploy.apps" │
    │ Gatekeeper:   │       │               │
    │ "No dot?      │       │ Gatekeeper:   │
    │  You're local │       │ "I see the    │
    │  (core)"      │       │  dot! You     │
    │               │       │  declared it" │
    │ IMPLICIT      │       │ EXPLICIT      │
    └───────┬───────┘       └───────┬───────┘
            │                       │
            └───────────┬───────────┘
                        │
                        ▼
              SAME FOREST (core: "")
              or DECLARED FOREST (apps, batch...)
```

#### Mnemonic

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│   "The UNMARKED jackal is ASSUMED local,                            │
│    The BLUE-MARKED jackal DECLARES he's local,                      │
│    Both end up in the same place -                                  │
│    but one was GUESSED, one was STATED."                            │
│                                                                     │
│   🦊 secrets   = Implicit (no dot, assumed core)                    │
│   🔵 secrets.  = Explicit (dot declares core)                       │
│   🦁 deploy.apps = Explicit (dot declares apps)                     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Identity Hash: The Collar Tag (Twin Jackals Problem)

#### Do Secrets Exist Outside Core?

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  STANDARD KUBERNETES: The Single Jackal                             │
│  ══════════════════════════════════════                             │
│                                                                     │
│         🦊 secrets                                                  │
│            │                                                        │
│            └──→ Lives ONLY in core forest ("")                      │
│                 There is no secrets.apps                            │
│                 There is no secrets.batch                           │
│                 Just ONE secrets in ONE place                       │
│                                                                     │
│  Like a single jackal - only one exists, easy to identify.          │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### The KCP Twist: Twin Blue Jackals

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  KCP WITH PERMISSION CLAIMS: The Twin Jackals                       │
│  ════════════════════════════════════════════                       │
│                                                                     │
│  Two APIExports BOTH want access to "secrets" (core group):         │
│                                                                     │
│     🔵 cert-manager                  🔵 vault                       │
│        │                                │                           │
│        │ "I want secrets"               │ "I want secrets"          │
│        │                                │                           │
│        ▼                                ▼                           │
│   ┌─────────────┐                 ┌─────────────┐                   │
│   │ COLLAR TAG  │                 │ COLLAR TAG  │                   │
│   │ abc123      │                 │ xyz789      │                   │
│   │ (identity)  │                 │ (identity)  │                   │
│   └─────────────┘                 └─────────────┘                   │
│                                                                     │
│   SAME color (blue/secrets)                                         │
│   SAME forest (core group "")                                       │
│   DIFFERENT collar (identity hash)                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### The Gatekeeper's Dilemma

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  WITHOUT COLLAR TAG:                                                │
│  ───────────────────                                                │
│                                                                     │
│  User: "Let the blue jackal (secrets) into my workspace"            │
│                                                                     │
│  Gatekeeper: "Which one?! I see TWO blue jackals!"                  │
│                                                                     │
│       🔵          🔵                                                │
│    cert-mgr    vault                                                │
│       ?          ?                                                  │
│                                                                     │
│  kubectl kcp claims accept apibinding my-binding secrets            │
│       → ERROR: Ambiguous! Multiple claims for secrets               │
│                                                                     │
│  ═══════════════════════════════════════════════════════════════    │
│                                                                     │
│  WITH COLLAR TAG:                                                   │
│  ────────────────                                                   │
│                                                                     │
│  User: "Let the blue jackal WITH COLLAR abc123 in"                  │
│                                                                     │
│  Gatekeeper: "Ah! The cert-manager one. Come in!"                   │
│                                                                     │
│       🔵  ←────── ✓ This one!                                       │
│    [abc123]                                                         │
│                                                                     │
│  kubectl kcp claims accept apibinding my-binding secrets \          │
│      --identity-hash=abc123                                         │
│       → SUCCESS: Accepted cert-manager's claim to secrets           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### The Three Identifiers (Color, Forest, Collar)

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  To uniquely identify a permission claim, you need THREE things:    │
│                                                                     │
│  ┌─────────────┬─────────────────┬──────────────────────────────┐   │
│  │ IDENTIFIER  │ JACKAL ANALOGY  │ CODE                         │   │
│  ├─────────────┼─────────────────┼──────────────────────────────┤   │
│  │ Resource    │ Color (Blue)    │ claim.Resource = "secrets"   │   │
│  │ Group       │ Forest (Core)   │ claim.Group = ""             │   │
│  │ Identity    │ Collar Tag      │ claim.IdentityHash = "abc123"│   │
│  └─────────────┴─────────────────┴──────────────────────────────┘   │
│                                                                     │
│  Single jackal?  → Color + Forest enough                            │
│  Twin jackals?   → Need the Collar Tag too!                         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### Visual: The Claim Key

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  How claims are uniquely identified in code (claimKey function):    │
│                                                                     │
│  func claimKey(group, resource, identityHash string) string {       │
│      return fmt.Sprintf("%s.%s.%s", resource, group, identityHash)  │
│  }                                                                  │
│                                                                     │
│  Examples:                                                          │
│  ─────────                                                          │
│                                                                     │
│  secrets..abc123        →  secrets in core, cert-manager's claim    │
│     ↑    ↑  ↑                                                       │
│     │    │  └── collar (identity)                                   │
│     │    └───── forest (group, empty = core)                        │
│     └────────── color (resource)                                    │
│                                                                     │
│  secrets..xyz789        →  secrets in core, vault's claim           │
│  deployments.apps.def456 → deployments in apps, someone's claim     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### Memory Palace: The Twin Jackals Gate

```
                        🚪 PERMISSION GATE
                             │
                             │ "Who wants in?"
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
         ┌────────┐    ┌────────┐    ┌────────┐
         │ 🦊     │    │ 🔵     │    │ 🔵🔵   │
         │ Single │    │ Single │    │ Twins! │
         │ unmarked    │ blue   │    │ both   │
         │        │    │        │    │ blue   │
         └───┬────┘    └───┬────┘    └───┬────┘
             │             │             │
             ▼             ▼             ▼
        "You're the   "You're the   "Which one?
         only one,     only blue     Show me your
         come in"      one, come in" COLLAR TAG!"
             │             │             │
             │             │             ▼
             │             │      ┌──────────────┐
             │             │      │ --identity-  │
             │             │      │ hash=abc123  │
             │             │      └──────────────┘
             │             │             │
             ▼             ▼             ▼
        ┌─────────────────────────────────────┐
        │           WORKSPACE                 │
        │    (Access granted to claim)        │
        └─────────────────────────────────────┘
```

#### Mnemonic: "Color, Forest, Collar"

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│   "When ONE jackal roams the forest,                                │
│    Color and Forest tell the tale.                                  │
│    When TWIN jackals look the same,                                 │
│    Check the Collar - that's the name!"                             │
│                                                                     │
│   Resource (Color)  + Group (Forest) + IdentityHash (Collar)        │
│        ↓                   ↓                   ↓                    │
│    "secrets"      +      ""         +     "abc123"                  │
│                                                                     │
│   Single APIExport claiming secrets? → No collar needed             │
│   Multiple APIExports claiming secrets? → Collar required!          │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### The Collar is Sewn at Birth (Identity Hash Lifecycle)

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  COMMON MISCONCEPTION:                                              │
│  "The identity hash is added when there's a conflict"               │
│                                                                     │
│  REALITY:                                                           │
│  "The identity hash ALWAYS exists - the CLI just doesn't            │
│   ASK for it until there's ambiguity"                               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

##### Timeline: The Tale of Two Jackals

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  DAY 1: cert-manager APIExport is born                              │
│  ════════════════════════════════════                               │
│                                                                     │
│     🔵 cert-manager                                                 │
│     [abc123] ← Collar sewn at BIRTH                                 │
│                                                                     │
│     The jackal is born WITH its collar.                             │
│     Identity hash = abc123 (generated from APIExport identity)      │
│                                                                     │
│  ───────────────────────────────────────────────────────────────    │
│                                                                     │
│  DAY 2: User accepts the claim                                      │
│  ═════════════════════════════                                      │
│                                                                     │
│     kubectl kcp claims accept apibinding my-binding secrets         │
│                                                                     │
│     Gatekeeper: "Only one blue jackal? Come in!"                    │
│                 (Doesn't ask for collar - no need)                  │
│                                                                     │
│     BUT INTERNALLY: Claim stored as:                                │
│     {                                                               │
│       resource: "secrets",                                          │
│       group: "",                                                    │
│       identityHash: "abc123",  ← ALWAYS STORED                      │
│       state: "Accepted"                                             │
│     }                                                               │
│                                                                     │
│  ───────────────────────────────────────────────────────────────    │
│                                                                     │
│  DAY 3: vault APIExport is born                                     │
│  ═════════════════════════════                                      │
│                                                                     │
│     🔵 cert-manager          🔵 vault                               │
│     [abc123]                 [xyz789] ← NEW jackal, own collar      │
│                                                                     │
│     Now TWO jackals exist, each with their birth collar.            │
│                                                                     │
│  ───────────────────────────────────────────────────────────────    │
│                                                                     │
│  DAY 4: User wants to accept vault's claim                          │
│  ═════════════════════════════════════════                          │
│                                                                     │
│     kubectl kcp claims accept apibinding my-binding secrets         │
│                                                                     │
│     Gatekeeper: "HALT! I see TWO blue jackals!"                     │
│                 "Which one do you mean?"                            │
│                                                                     │
│       🔵          🔵                                                │
│    [abc123]    [xyz789]                                             │
│       ?          ?                                                  │
│                                                                     │
│     → ERROR: Ambiguous!                                             │
│                                                                     │
│     kubectl kcp claims accept ... secrets --identity-hash=xyz789    │
│                                                                     │
│     Gatekeeper: "Collar xyz789? That's vault. Come in!"             │
│                                                                     │
│     → SUCCESS                                                       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

##### The Key Insight

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  ┌─────────────────┬────────────────────┬────────────────────────┐  │
│  │ ASPECT          │ REALITY            │ JACKAL ANALOGY         │  │
│  ├─────────────────┼────────────────────┼────────────────────────┤  │
│  │ Identity hash   │ ALWAYS present     │ Collar sewn at birth   │  │
│  │ existence       │ from Day 1         │                        │  │
│  ├─────────────────┼────────────────────┼────────────────────────┤  │
│  │ CLI requirement │ Only when          │ Gatekeeper only ASKS   │  │
│  │ for --identity  │ ambiguous          │ when twins appear      │  │
│  ├─────────────────┼────────────────────┼────────────────────────┤  │
│  │ Already         │ Stored WITH its    │ First jackal always    │  │
│  │ accepted claim  │ identity hash      │ had collar abc123      │  │
│  ├─────────────────┼────────────────────┼────────────────────────┤  │
│  │ New claim       │ Has its OWN        │ Second jackal born     │  │
│  │                 │ identity hash      │ with collar xyz789     │  │
│  └─────────────────┴────────────────────┴────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

##### Mnemonic: "Born with Collar"

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│   "Every jackal is BORN with a collar,                              │
│    The gatekeeper just doesn't CHECK it                             │
│    until a TWIN arrives."                                           │
│                                                                     │
│   Identity hash: EXISTS from creation                               │
│   --identity-hash flag: REQUIRED only when ambiguous                │
│                                                                     │
│   The data is always there.                                         │
│   The CLI just doesn't demand it until necessary.                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### The Three-Way Relationship

```
                    ┌─────────────────┐
                    │   APIExport     │
                    │   (Provider)    │
                    │                 │
                    │ "I want access  │
                    │  to secrets"    │
                    └────────┬────────┘
                             │
              spec.permissionClaims[]:
              - resource: secrets
              - group: ""
              - verbs: [get, list]
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                        APIBinding                               │
│                   "<apibinding_name>"                           │
│                                                                 │
│  status.exportPermissionClaims[]:    ←── Copied from APIExport │
│    - secrets (what provider wants)                              │
│    - configmaps                                                 │
│                                                                 │
│  spec.permissionClaims[]:            ←── User's decisions       │
│    - secrets.<resource.group>: Accepted   ✓                     │
│    - configmaps: Rejected                 ✗                     │
└─────────────────────────────────────────────────────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │   Controller    │
                    │                 │
                    │ Applies labels  │
                    │ to grant access │
                    └─────────────────┘
```

### Matching Logic in Code

```
accept.go:acceptClaim() - Finding the right claim:

for each exportClaim in APIExport's claims:
    if exportClaim.Resource == <resource>      // e.g., "secrets"
       AND exportClaim.Group == <group>        // e.g., "" (core)
       AND (identityHash matches OR not specified):

           → Found it! Set state = "Accepted"
```

### Identity Hash: The Disambiguator

When multiple APIExports claim the same resource.group:

```
┌─────────────────────────────────────────────────────────────────┐
│  APIExport "cert-manager" claims:  secrets (identity: abc123)   │
│  APIExport "vault"        claims:  secrets (identity: xyz789)   │
│                                                                 │
│  To accept cert-manager's claim specifically:                   │
│  kubectl kcp claims accept apibinding my-binding secrets \      │
│      --identity-hash=abc123                                     │
└─────────────────────────────────────────────────────────────────┘
```

### Summary Table

| Argument | Purpose | Example | Maps To |
|----------|---------|---------|---------|
| `<apibinding_name>` | Which APIBinding to modify | `my-binding` | `binding.Name` |
| `<resource.group>` | Which claim to accept/reject | `secrets.` | `claim.Resource` + `claim.Group` |
| `--identity-hash` | Disambiguate same resource | `abc123` | `claim.IdentityHash` |
| `--all` | Accept/reject all claims | - | Iterate all export claims |

## Quick Reference

| Command | File | Key Function |
|---------|------|--------------|
| `claims` | cmd/cmd.go:48 | Parent command |
| `claims get apibinding` | plugin/claims.go:80 | `Run()` |
| `claims accept apibinding` | plugin/accept.go:88 | `Run()` |
| `claims reject apibinding` | plugin/reject.go:88 | `Run()` |
