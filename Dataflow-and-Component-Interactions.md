# DeepWiki Q&A with Code Context for Repository: thesavant42/layerslayer
## Q1
How do the Component Interactions and Data Flows work?
### Answer
Layerslayer's component interactions follow a layered architecture with clear data flow patterns between four core modules. The system operates through orchestrated HTTP requests to Docker Registry APIs, with authentication, manifest handling, and blob operations flowing through distinct pathways.

## Core Component Architecture

The system consists of four main modules with unidirectional dependencies:

- **layerslayer.py**: CLI orchestrator and entry point layerslayer:59-157 
- **fetcher.py**: Registry client handling all HTTP operations layerslayer:1-166 
- **utils.py**: Foundation utilities with zero dependencies layerslayer:1-44 
- **parser.py**: Legacy manifest parsing module (currently unused)

## Key Data Flow Patterns

### 1. Token Management Flow
Authentication flows through a coordinated sequence across modules:

```mermaid
sequenceDiagram
    participant main as "main() in layerslayer.py"
    participant load_token as "load_token() in utils.py"
    participant get_manifest as "get_manifest() in fetcher.py"
    participant fetch_pull_token as "fetch_pull_token() in fetcher.py"
    participant save_token as "save_token() in utils.py"
    
    main->>load_token: load_token("token.txt")
    load_token-->>main: token or None
    main->>get_manifest: get_manifest(image_ref, token)
    
    alt 401 Unauthorized
        get_manifest->>fetch_pull_token: fetch_pull_token(user, repo)
        fetch_pull_token->>save_token: save_token(token, "token_pull.txt")
        fetch_pull_token-->>get_manifest: new_token
        get_manifest->>get_manifest: Retry request
    end
    
    get_manifest-->>main: manifest_data
```

The flow starts with `main()` calling `load_token()` layerslayer:78-83 , then proceeds to `get_manifest()` which handles automatic token refresh on 401 responses layerslayer:62-69 .

### 2. Image Reference Resolution
All registry operations begin with standardized image parsing:

```mermaid
flowchart LR
    input["Image Reference<br/>'user/repo:tag'"]
    parse["parse_image_ref()<br/>utils.py"]
    components["Tuple<br/>(user, repo, tag)"]
    url["registry_base_url()<br/>utils.py"]
    endpoint["Full URL<br/>'registry-1.docker.io/v2/user/repo'"]
    
    input --> parse
    parse --> components
    components --> url
    url --> endpoint
```

The `parse_image_ref()` function normalizes library images and defaults to "latest" tag layerslayer:6-16 , while `registry_base_url()` constructs standardized API endpoints layerslayer:18-19 .

### 3. Manifest Retrieval and Platform Selection
Multi-architecture images require two-phase manifest handling:

```mermaid
flowchart TD
    start["get_manifest(image_ref, token)"]
    manifest["Manifest JSON"]
    check{"manifests field exists?"}
    
    multi["Multi-arch manifest index"]
    display["Display platforms to user<br/>layerslayer.py"]
    select["User selects platform"]
    fetch2["get_manifest() with specific_digest"]
    platform_manifest["Platform-specific manifest"]
    
    single["Single-arch manifest"]
    
    start --> manifest
    manifest --> check
    check -->|"Yes"| multi
    check -->|"No"| single
    
    multi --> display
    display --> select
    select --> fetch2
    fetch2 --> platform_manifest
    
    single --> layers["Extract layers array"]
    platform_manifest --> layers
```

Platform selection logic is implemented in `layerslayer.py` layerslayer:93-106 , with `get_manifest()` supporting both tag and digest-based retrieval layerslayer:49-78 .

### 4. Blob Operations: Peek vs Download
The system provides two distinct blob processing strategies:

| Operation | Function | Streaming | Storage | Use Case |
|-----------|----------|-----------|---------|----------|
| **Peek** | `peek_layer_blob()` | Load fully into memory | None (temporary `io.BytesIO`) | Quick content inspection |
| **Download** | `download_layer_blob()` | Stream chunks to disk | Persistent file in `downloads/` | Layer extraction |

**Peek Implementation:**
```python
tar_bytes = io.BytesIO(resp.content)
with tarfile.open(fileobj=tar_bytes, mode="r:gz") as tar:
    for member in tar.getmembers():
        # List contents without extraction
``` layerslayer:157-165 

**Download Implementation:**
```python
with open(path, "wb") as f:
    for chunk in resp.iter_content(chunk_size=8192):
        if chunk:
            f.write(chunk)
``` layerslayer:132-135 

## Operational Mode Data Flows

The system supports three distinct execution modes with different data flow patterns:

### Interactive Mode
- User selects specific layers for inspection layerslayer:141-147 
- Per-layer peek followed by optional download prompt layerslayer:149-154 

### Batch Peek Mode (`--peek-all`)
- Sequential peek of all layers without download prompts layerslayer:120-125 

### Batch Save Mode (`--save-all`)
- Direct download of all layers without content listing layerslayer:128-133 

## Session and Connection Management

All HTTP operations share a persistent `requests.Session()` instance layerslayer:16-19 , providing:
- Connection pooling and reuse
- Consistent headers across requests
- Automatic token injection after authentication

This session-based approach optimizes performance for multi-layer operations and maintains authentication state throughout the workflow.

## Notes

The component interactions demonstrate a clean separation of concerns with the CLI orchestrator (`layerslayer.py`) coordinating all operations, the registry client (`fetcher.py`) handling external communication, and utilities (`utils.py`) providing foundational services. The data flows are primarily request-response patterns with the Docker Registry API, augmented by local file system operations for token caching and layer storage.

Wiki pages you might want to explore:
- [System Design Overview (thesavant42/layerslayer)](/wiki/thesavant42/layerslayer#4.1)
- [Core Modules (thesavant42/layerslayer)](/wiki/thesavant42/layerslayer#4.2)
### Citations
**File:** layerslayer.py (L59-157)
```python
def main():
    args = parse_args()

    # set up logging/tee if requested
    if args.log_file:
        log_f = open(args.log_file, "w", encoding="utf-8")
        sys.stdout = Tee(sys.stdout, log_f)
        sys.stderr = Tee(sys.stderr, log_f)

    print(" Welcome to Layerslayer \n")

    # choose image from CLI or prompt
    if args.image_ref:
        image_ref = args.image_ref
    else:
        image_ref = input(
            "Enter image (user/repo:tag) [default: moby/buildkit:latest]: "
        ).strip() or "moby/buildkit:latest"

    token = load_token("token.txt")
    if token:
        print(" Loaded token from token.txt")
        print(" Using loaded token.")
    else:
        print(" No token found; proceeding anonymously.")

    # — Unpack whatever get_manifest returns (tuple of (json, token)) —
    result = get_manifest(image_ref, token)
    if isinstance(result, tuple):
        manifest_index, token = result
    else:
        manifest_index = result

    # — Handle multi-arch vs single-arch manifests —
    if manifest_index.get("manifests"):
        platforms = manifest_index["manifests"]
        print("\nAvailable platforms:")
        for i, m in enumerate(platforms):
            plat = m["platform"]
            print(f" [{i}] {plat['os']}/{plat['architecture']}")
        choice = int(input("Select a platform [0]: ") or 0)
        digest = platforms[choice]["digest"]
        # fetch the chosen platform’s manifest (unpack again if needed)
        result = get_manifest(image_ref, token, specific_digest=digest)
        if isinstance(result, tuple):
            full_manifest, token = result
        else:
            full_manifest = result
    else:
        full_manifest = manifest_index
        print(f"\nSingle-arch image detected; using manifest directly")

    # — Fetch and display build steps —
    steps = fetch_build_steps(image_ref, full_manifest["config"]["digest"], token)
    print("\nBuild steps:")
    for idx, cmd in enumerate(steps):
        print(f" [{idx}] {cmd}")

    layers = full_manifest["layers"]

    # — peek-all mode? —
    if args.peek_all:
        print("\n📂 Peeking into all layers:")
        for idx, layer in enumerate(layers):
            print(f"\n⦿ Layer [{idx}] {layer['digest']}")
            peek_layer_blob(image_ref, layer["digest"], token)
        return

    # — save-all mode? —
    if args.save_all:
        print("\n Downloading all layers:")
        for idx, layer in enumerate(layers):
            print(f"Downloading Layer [{idx}] {layer['digest']} …")
            download_layer_blob(image_ref, layer["digest"], layer["size"], token)
        return

    # — default interactive mode —
    print("\nLayers:")
    for idx, layer in enumerate(layers):
        size = human_readable_size(layer["size"])
        print(f" [{idx}] {layer['digest']} - {size}")

    sel = input(
        "\nLayers to peek (comma-separated INDEX or ALL) [default: ALL]: "
    ).strip()
    if not sel or sel.upper() == "ALL":
        indices = list(range(len(layers)))
    else:
        indices = [int(i) for i in sel.split(",")]

    for idx in indices:
        layer = layers[idx]
        print(f"\n⦿ Layer [{idx}] {layer['digest']}")
        peek_layer_blob(image_ref, layer["digest"], token)
        if input("Download this layer? (y/N) ").strip().lower() == "y":
            download_layer_blob(image_ref, layer["digest"], layer["size"], token)

if __name__ == "__main__":
    main()
```
**File:** fetcher.py (L1-166)
```python
# fetcher.py
#  Layerslayer registry fetch helpers with resilient token handling

import os
import requests
import tarfile
import io
from utils import (
    parse_image_ref,
    registry_base_url,
    human_readable_size,
    save_token,
)

# Persistent session to reuse headers & TCP connections for registry calls
session = requests.Session()
session.headers.update({
    "Accept": "application/vnd.docker.distribution.manifest.v2+json"
})

def fetch_pull_token(user, repo):
    """
    Retrieve a Docker Hub pull token (anonymous or authenticated).
    Bypasses the shared session so no extra headers confuse the auth endpoint.
    """
    auth_url = (
        f"https://auth.docker.io/token"
        f"?service=registry.docker.io&scope=repository:{user}/{repo}:pull"
    )
    try:
        # Use plain requests.get() here—no Accept or stale Auth headers
        resp = requests.get(auth_url)
        resp.raise_for_status()
    except requests.RequestException as e:
        print(f" Warning: pull-token endpoint error: {e}")
        return None

    token = resp.json().get("token")
    if not token:
        print(" Warning: token endpoint returned no token")
        return None

    save_token(token, filename="token_pull.txt")
    print(" Saved pull token to token_pull.txt.")
    # Now inject the fresh token into our session for all registry calls
    session.headers["Authorization"] = f"Bearer {token}"
    return token

def get_manifest(image_ref, token=None, specific_digest=None):
    """
    Fetch either a multi-arch manifest list or a single-arch manifest.
    On 401, attempts one token refresh; if still 401, exits with a friendly message.
    """
    user, repo, tag = parse_image_ref(image_ref)
    ref = specific_digest or tag
    url = f"{registry_base_url(user, repo)}/manifests/{ref}"

    # If caller provided a token, set it before the request
    if token:
        session.headers["Authorization"] = f"Bearer {token}"

    resp = session.get(url)
    if resp.status_code == 401:
        print(" Unauthorized. Fetching fresh pull token...")
        new_token = fetch_pull_token(user, repo)
        if new_token:
            resp = session.get(url)
        else:
            print(" Proceeding without refreshed token.")

    if resp.status_code == 401:
        # Final unauthorized → clean exit
        print(f"X Error: Unauthorized fetching manifest for {image_ref}.")
        print("   • Ensure the image exists and token.txt (if used) is valid.")
        raise SystemExit(1)

    resp.raise_for_status()
    return resp.json()

def fetch_build_steps(image_ref, config_digest, token=None):
    """
    Download the image config blob and parse Dockerfile 'created_by' history.
    """
    user, repo, _ = parse_image_ref(image_ref)
    url = f"{registry_base_url(user, repo)}/blobs/{config_digest}"

    resp = session.get(url)
    if resp.status_code == 401:
        print(" Unauthorized. Fetching fresh pull token...")
        new_token = fetch_pull_token(user, repo)
        if new_token:
            resp = session.get(url)
        else:
            print(" Proceeding without refreshed token.")

    resp.raise_for_status()
    config = resp.json()

    steps = []
    for entry in config.get("history", []):
        step = entry.get("created_by", "").strip()
        if entry.get("empty_layer", False):
            step += " (metadata only)"
        steps.append(step)
    return steps

def download_layer_blob(image_ref, digest, size, token=None):
    """
    Stream a layer blob to disk as a .tar.gz file.
    """
    user, repo, _ = parse_image_ref(image_ref)
    url = f"{registry_base_url(user, repo)}/blobs/{digest}"

    resp = session.get(url, stream=True)
    if resp.status_code == 401:
        print(" Unauthorized. Fetching fresh pull token...")
        new_token = fetch_pull_token(user, repo)
        if new_token:
            resp = session.get(url, stream=True)
        else:
            print(" Proceeding without refreshed token.")

    resp.raise_for_status()

    user_repo = f"{user}_{repo}"
    output_dir = os.path.join("downloads", user_repo, "latest")
    os.makedirs(output_dir, exist_ok=True)

    filename = digest.replace(":", "_") + ".tar.gz"
    path = os.path.join(output_dir, filename)

    with open(path, "wb") as f:
        for chunk in resp.iter_content(chunk_size=8192):
            if chunk:
                f.write(chunk)

    print(f"[+] Saved layer {digest} to {path}")

def peek_layer_blob(image_ref, digest, token=None):
    """
    Download a layer blob into memory and list its contents.
    """
    user, repo, _ = parse_image_ref(image_ref)
    url = f"{registry_base_url(user, repo)}/blobs/{digest}"

    resp = session.get(url, stream=True)
    if resp.status_code == 401:
        print(" Unauthorized. Fetching fresh pull token...")
        new_token = fetch_pull_token(user, repo)
        if new_token:
            resp = session.get(url, stream=True)
        else:
            print(" Proceeding without refreshed token.")

    resp.raise_for_status()

    tar_bytes = io.BytesIO(resp.content)
    with tarfile.open(fileobj=tar_bytes, mode="r:gz") as tar:
        print("\n Layer contents:\n")
        for member in tar.getmembers():
            if member.isdir():
                print(f"📂 {member.name}/")
            else:
                size = human_readable_size(member.size)
                print(f"  📄 {member.name} ({size})")

```
**File:** utils.py (L1-44)
```python
# utils.py
#  Layerslayer utilities

import os

def parse_image_ref(image_ref):
    if ":" in image_ref:
        repo, tag = image_ref.split(":")
    else:
        repo = image_ref
        tag = "latest"
    if "/" in repo:
        user, repo = repo.split("/", 1)
    else:
        user = "library"
    return user, repo, tag

def registry_base_url(user, repo):
    return f"https://registry-1.docker.io/v2/{user}/{repo}"

def auth_headers(token=None):
    headers = {"Accept": "application/vnd.docker.distribution.manifest.v2+json"}
    if token:
        headers["Authorization"] = f"Bearer {token}"
    return headers

def human_readable_size(size):
    for unit in ["B", "KB", "MB", "GB"]:
        if size < 1024.0:
            return f"{size:.1f} {unit}"
        size /= 1024.0
    return f"{size:.1f} TB"

def load_token(filename):
    if os.path.exists(filename):
        with open(filename, "r") as f:
            return f.read().strip()
    return None

def save_token(token, filename="token.txt"):
    with open(filename, "w") as f:
        f.write(token)


```