# KCP Codebase Learning Guide

A comprehensive guide to understanding the kcp (Kubernetes Control Plane) project structure and components.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Directory Structure](#2-directory-structure)
3. [API Types & Custom Resources](#3-api-types--custom-resources)
4. [Server Components](#4-server-components)
5. [Controllers & Reconcilers](#5-controllers--reconcilers)
6. [CLI Tools](#6-cli-tools)
7. [Configuration & Bootstrap](#7-configuration--bootstrap)
8. [Testing](#8-testing)
9. [Learning Path](#9-learning-path)

---

## 1. Project Overview

KCP is a Kubernetes-like control plane that provides:
- **Multi-tenancy** via isolated logical clusters (workspaces)
- **API Federation** through APIExport/APIBinding model
- **Hierarchical Organization** with workspace trees
- **Shardable Architecture** for horizontal scaling

### Key Concepts

| Concept | Description |
|---------|-------------|
| **Workspace** | Isolated logical cluster for a tenant |
| **APIExport** | Provider exposes APIs to consumers |
| **APIBinding** | Consumer binds to provider's APIs |
| **LogicalCluster** | Internal representation of a workspace |
| **Shard** | KCP server instance for horizontal scaling |

---

## 2. Directory Structure

```
kcp/
├── cmd/                    # Binary entrypoints
│   ├── kcp/               # Main KCP server
│   ├── kcp-front-proxy/   # Routing proxy
│   ├── virtual-workspaces/# Virtual workspace server
│   ├── cache-server/      # Cache endpoint server
│   └── test-server/       # Development server
│
├── pkg/                    # Core packages
│   ├── server/            # API server implementation
│   ├── reconciler/        # Controllers
│   ├── authorization/     # RBAC & permissions
│   ├── admission/         # Admission webhooks
│   ├── virtual/           # Virtual workspace logic
│   └── proxy/             # Request routing
│
├── staging/               # External modules
│   └── src/github.com/kcp-dev/
│       ├── sdk/           # API types & clients
│       ├── cli/           # kubectl-kcp plugin
│       ├── client-go/     # Extended client-go
│       └── apimachinery/  # API machinery helpers
│
├── config/                # Configuration
│   ├── crds/             # CRD definitions
│   ├── root/             # Root workspace bootstrap
│   └── root-phase0/      # Phase 0 bootstrap
│
└── test/                  # Tests
    ├── e2e/              # End-to-end tests
    └── integration/      # Integration tests
```

---

## 3. API Types & Custom Resources

### Location
`staging/src/github.com/kcp-dev/sdk/apis/`

### API Groups

#### 3.1 Tenancy APIs (`tenancy.kcp.io/v1alpha1`)

**Files:**
- `staging/src/github.com/kcp-dev/sdk/apis/tenancy/v1alpha1/types_workspace.go`
- `staging/src/github.com/kcp-dev/sdk/apis/tenancy/v1alpha1/types_workspacetype.go`

**Resources:**

| Resource | Purpose |
|----------|---------|
| `Workspace` | Represents an isolated tenant workspace |
| `WorkspaceType` | Template defining workspace behavior |

**Workspace Key Fields:**
```go
type WorkspaceSpec struct {
    Type       WorkspaceTypeReference  // Reference to WorkspaceType
    Location   WorkspaceLocation       // Scheduling location
}

type WorkspaceStatus struct {
    Phase       WorkspacePhaseType     // Scheduling, Initializing, Ready
    URL         string                 // API server URL
    Cluster     string                 // LogicalCluster name
    Conditions  []Condition
}
```

#### 3.2 APIs (`apis.kcp.io/v1alpha1`, `v1alpha2`)

**Files:**
- `staging/src/github.com/kcp-dev/sdk/apis/apis/v1alpha1/types_apiexport.go`
- `staging/src/github.com/kcp-dev/sdk/apis/apis/v1alpha1/types_apibinding.go`
- `staging/src/github.com/kcp-dev/sdk/apis/apis/v1alpha2/types_apibinding.go`

**Resources:**

| Resource | Purpose |
|----------|---------|
| `APIExport` | Provider exposes APIs for binding |
| `APIBinding` | Consumer binds to an APIExport |
| `APIResourceSchema` | Schema definition for API resources |
| `APIConversion` | Version conversion rules |

**APIExport Key Fields:**
```go
type APIExportSpec struct {
    LatestResourceSchemas  []string           // Referenced schemas
    PermissionClaims       []PermissionClaim  // Requested permissions
}
```

**APIBinding Key Fields:**
```go
type APIBindingSpec struct {
    Reference         BindingReference              // Points to APIExport
    PermissionClaims  []AcceptablePermissionClaim   // Accept/reject claims
}

type BindingReference struct {
    Export *ExportBindingReference  // Path + Name of APIExport
}
```

#### 3.3 Core APIs (`core.kcp.io/v1alpha1`)

**Files:**
- `staging/src/github.com/kcp-dev/sdk/apis/core/v1alpha1/logicalcluster_types.go`
- `staging/src/github.com/kcp-dev/sdk/apis/core/v1alpha1/shard_types.go`

**Resources:**

| Resource | Purpose |
|----------|---------|
| `LogicalCluster` | Internal workspace representation |
| `Shard` | KCP server instance |

#### 3.4 Cache APIs (`cache.kcp.io/v1alpha1`)

**Files:**
- `staging/src/github.com/kcp-dev/sdk/apis/cache/v1alpha1/types_cachedresource.go`

**Resources:**

| Resource | Purpose |
|----------|---------|
| `CachedResource` | Published resource across workspaces |
| `CachedResourceEndpointSlice` | Endpoints for cached resources |

---

## 4. Server Components

### 4.1 Main KCP Server

**Location:** `cmd/kcp/`

**Entry Point:** `cmd/kcp/kcp.go`

**Key Files:**
- `pkg/server/server.go` - Server struct and initialization
- `pkg/server/config.go` - Configuration
- `pkg/server/controllers.go` - Controller registration
- `pkg/server/handler.go` - Request handling

**Server Composition:**
```
KCP Server
├── API Extensions Server (CRDs)
├── Generic Control Plane API Server
├── Virtual Resources Server
├── MiniAggregator
└── Virtual Root API Server
```

### 4.2 Front Proxy

**Location:** `cmd/kcp-front-proxy/`

**Purpose:** Routes requests to appropriate logical clusters based on workspace path.

**Key Files:**
- `cmd/kcp-front-proxy/main.go`
- `pkg/proxy/` - Proxy logic

### 4.3 Virtual Workspaces

**Location:** `cmd/virtual-workspaces/`

**Purpose:** Serves virtual workspace APIs and projections.

**Key Files:**
- `cmd/virtual-workspaces/main.go`
- `pkg/virtual/` - Virtual workspace framework

### 4.4 Cache Server

**Location:** `cmd/cache-server/`

**Purpose:** Serves cached resource endpoints.

---

## 5. Controllers & Reconcilers

### Location
`pkg/reconciler/`

### 5.1 APIs Controllers

**Directory:** `pkg/reconciler/apis/`

| Controller | File | Purpose |
|------------|------|---------|
| APIBinding | `apibinding/apibinding_controller.go` | Manages APIBinding lifecycle |
| APIExport | `apiexport/apiexport_controller.go` | Manages APIExport identity & URLs |
| APIBindingDeletion | `apibindingdeletion/` | Handles binding deletion |
| PermissionClaimLabel | `permissionclaimlabel/` | Labels for permission claims |

**APIBinding Controller Flow:**
```
1. Watch APIBinding resources
2. Validate APIExport reference
3. Retrieve APIResourceSchemas from export
4. Create CRDs in consumer workspace
5. Process permission claims
6. Update binding status (Phase: Binding → Bound)
```

### 5.2 Tenancy Controllers

**Directory:** `pkg/reconciler/tenancy/`

| Controller | File | Purpose |
|------------|------|---------|
| Workspace | `workspace/workspace_reconcile.go` | Workspace scheduling & lifecycle |
| WorkspaceType | `workspacetype/` | Type validation |
| Initialization | `initialization/` | Workspace initialization |

**Workspace Controller Flow:**
```
1. Watch Workspace resources
2. Schedule to appropriate shard
3. Create LogicalCluster
4. Initialize with default APIBindings
5. Update status (Phase: Ready)
```

### 5.3 Core Controllers

**Directory:** `pkg/reconciler/core/`

| Controller | File | Purpose |
|------------|------|---------|
| LogicalCluster | `logicalcluster/logicalcluster_controller.go` | Cluster initialization |
| LogicalClusterDeletion | `logicalclusterdeletion/` | Deletion handling |
| Shard | `shard/` | Shard health monitoring |

### 5.4 Cache Controllers

**Directory:** `pkg/reconciler/cache/`

| Controller | Purpose |
|------------|---------|
| CachedResources | Manages resource publication |
| Replication | Replicates resources across clusters |

### Controller Pattern

All controllers follow this pattern:
```go
type Controller struct {
    queue        workqueue.RateLimitingInterface
    lister       Lister
    client       Client
}

func (c *Controller) Reconcile(ctx context.Context, key string) error {
    // 1. Get resource from cache
    // 2. Check if deleted
    // 3. Reconcile desired state
    // 4. Update status
    return nil
}
```

---

## 6. CLI Tools

### Location
`staging/src/github.com/kcp-dev/cli/`

### Structure
```
cli/
├── cmd/kubectl-kcp/cmd/
│   └── kubectlKcp.go          # Root command
├── pkg/
│   ├── workspace/             # Workspace commands
│   │   ├── cmd/cmd.go
│   │   └── plugin/
│   ├── bind/                  # Bind commands
│   │   ├── cmd/cmd.go
│   │   └── plugin/bind.go
│   ├── crd/                   # CRD commands
│   │   ├── cmd/cmd.go
│   │   └── plugin/
│   ├── claims/                # Claims commands
│   │   ├── cmd/cmd.go
│   │   └── plugin/
│   └── helpers/               # Shared helpers
```

### Current Commands

```
kubectl kcp
├── workspace (ws)    # Navigate workspaces
│   ├── use          # Switch workspace
│   ├── create       # Create workspace
│   └── list         # List workspaces
├── bind             # API binding
│   └── apiexport    # Bind to APIExport
├── crd              # CRD operations
│   └── snapshot     # Snapshot CRDs
└── claims           # Permission claims
    └── get
        └── apibinding
```

### Command Pattern

```go
// cmd/cmd.go
func New(streams genericclioptions.IOStreams) *cobra.Command {
    cmd := &cobra.Command{
        Use:   "command-name",
        Short: "Description",
        RunE: func(cmd *cobra.Command, args []string) error {
            return cmd.Help()
        },
    }

    opts := plugin.NewOptions(streams)
    subCmd := &cobra.Command{
        Use: "subcommand",
        RunE: func(cmd *cobra.Command, args []string) error {
            if err := opts.Complete(args); err != nil { return err }
            if err := opts.Validate(); err != nil { return err }
            return opts.Run(cmd.Context())
        },
    }
    opts.BindFlags(subCmd)
    cmd.AddCommand(subCmd)
    return cmd
}

// plugin/plugin.go
type Options struct {
    *base.Options
    // command-specific fields
}

func (o *Options) Complete(args []string) error { /* process args */ }
func (o *Options) Validate() error { /* validate options */ }
func (o *Options) Run(ctx context.Context) error { /* execute */ }
```

---

## 7. Configuration & Bootstrap

### 7.1 CRDs

**Location:** `config/crds/`

**Key CRDs:**
- `apis.kcp.io_apiexports.yaml`
- `apis.kcp.io_apibindings.yaml`
- `tenancy.kcp.io_workspaces.yaml`
- `tenancy.kcp.io_workspacetypes.yaml`
- `core.kcp.io_logicalclusters.yaml`
- `core.kcp.io_shards.yaml`

### 7.2 Bootstrap Resources

**Root Workspace Bootstrap:**
- `config/root-phase0/` - Phase 0 resources (minimal)
- `config/root/` - Full root workspace setup

**Bootstrap Flow:**
```
1. Start KCP server
2. Apply Phase 0 CRDs
3. Create root LogicalCluster
4. Apply root workspace resources
5. Initialize system workspaces
```

### 7.3 Feature Gates

**Location:** `pkg/features/kcp_features.go`

| Feature Gate | Purpose |
|--------------|---------|
| `WorkspaceMounts` | Enable workspace mounts |
| `CacheAPIs` | Enable cache APIs |
| `WorkspaceAuthentication` | Per-workspace OIDC |

---

## 8. Testing

### Location
`test/`

### 8.1 E2E Tests

**Directory:** `test/e2e/`

| Category | Tests |
|----------|-------|
| `apibinding/` | APIBinding lifecycle |
| `workspace/` | Workspace operations |
| `authorizer/` | Authorization |
| `cache/` | Caching |
| `conformance/` | K8s conformance |
| `virtualresources/` | Virtual resources |

### 8.2 Test Fixtures

**Location:** `test/e2e/fixtures/`

**Common Fixtures:**
- `apifixtures/` - APIExport/APIBinding helpers
- `wildwest/` - Test CRD (cowboys.wildwest.dev)

### 8.3 Running Tests

```bash
# Unit tests
make test

# E2E tests
make test-e2e

# Specific test
go test ./test/e2e/apibinding/...
```

---

## 9. Learning Path

### Phase 1: Fundamentals (Week 1)

1. **Understand Kubernetes basics**
   - CRDs, Controllers, Informers
   - client-go patterns

2. **Read API types**
   - Start with `Workspace` type
   - Then `APIExport` and `APIBinding`
   - Understand the relationship model

3. **Explore CLI**
   - Run `kubectl kcp workspace` commands
   - Read `pkg/workspace/plugin/` code

### Phase 2: Controllers (Week 2)

1. **Study Workspace controller**
   - `pkg/reconciler/tenancy/workspace/`
   - Trace the reconcile loop

2. **Study APIBinding controller**
   - `pkg/reconciler/apis/apibinding/`
   - Understand binding lifecycle

3. **Run tests**
   - `test/e2e/workspace/`
   - `test/e2e/apibinding/`

### Phase 3: Server Internals (Week 3)

1. **Server startup**
   - `cmd/kcp/kcp.go`
   - `pkg/server/server.go`

2. **Request flow**
   - Front proxy routing
   - Virtual workspace handling

3. **Authentication & Authorization**
   - `pkg/authorization/`
   - `pkg/admission/`

### Phase 4: Advanced Topics (Week 4)

1. **Sharding**
   - `Shard` resource
   - Multi-shard deployment

2. **Caching**
   - `CachedResource` model
   - Cache server

3. **Virtual workspaces**
   - `pkg/virtual/`
   - Projection logic

---

## Quick Reference

### Key File Locations

| Component | Path |
|-----------|------|
| Workspace type | `staging/src/github.com/kcp-dev/sdk/apis/tenancy/v1alpha1/types_workspace.go` |
| APIBinding type | `staging/src/github.com/kcp-dev/sdk/apis/apis/v1alpha2/types_apibinding.go` |
| APIExport type | `staging/src/github.com/kcp-dev/sdk/apis/apis/v1alpha1/types_apiexport.go` |
| Workspace controller | `pkg/reconciler/tenancy/workspace/workspace_reconcile.go` |
| APIBinding controller | `pkg/reconciler/apis/apibinding/apibinding_reconcile.go` |
| CLI root command | `staging/src/github.com/kcp-dev/cli/cmd/kubectl-kcp/cmd/kubectlKcp.go` |
| Server entry | `cmd/kcp/kcp.go` |
| CRDs | `config/crds/` |

### Common Commands

```bash
# Start KCP
kcp start

# Navigate workspaces
kubectl kcp workspace use root:myorg

# Create workspace
kubectl kcp workspace create myworkspace

# Bind to APIExport
kubectl kcp bind apiexport root:provider:myapi

# List APIBindings
kubectl get apibindings
```

---

## Next Steps

1. Clone and build the project
2. Run `kcp start` locally
3. Create test workspaces
4. Experiment with APIExport/APIBinding
5. Read controller code while debugging
