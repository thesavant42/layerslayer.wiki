## CI/CD
- Have a jenkins server or can replace
- Needs to be able to run python + depends but is otherwise not difficult to run this stack
- A trimmed container would be ideal

### Test Case Constraints
- Multi Architecture Manifest Support is required
- Single arch manifest support is required
- Multiple layers required to test peek-all and single-layer at a time serial peeks.
    - No single layer images for testing (no alpine or ubuntu)
- File Size A tiny container taking a long time to download is an indicator of a problem, A large container taking a long time to peek is not necessarily an indicator of a problem. Must be able to demonstrably say "this is taking longer than it should"

### KPI & Telemetry
We need to enhance telemtry and debug logging for all modules, so that when something breaks, we know which module is broken.

#### Metrics - file size
A "peek" means to view the printed filesystem properties in a simulated terminal output.
- Number of bytes used to interrogate the targz file.
- Example of a good metric might be:  "byte size of packets required to fully enumerate files" vs. actual file byte size

#### Metrics: Decompression Percentages vs file size
- Number of bytes used to interrogate the targz file.
- Example of a good metric might be:  "byte size of packets required to fully enumerate files" vs. actual file byte size

#### Metrics - Speed
- Peeking a layer should **not** take long; on average a fraction of the time to download the file natively. 
- Time is a strong indicator of a problem but is not a strong indicator of success
- Time stamps at each check point to track elapsed time

##### Peeking is meant to be fast!
Peeking does **NOT**:
- it does not **download the full layer!**
- it does not **download the full container!**
- it does not **decompress the full layer!**

#### Carving
Carving is fast in `peek-all`, this output from a previous version is running a carve against an ollama LLM container (16 gigs)
- Must succeed and must verify contents of carved file is as it should be

```bash
 lsng  python main.py --carve-file /etc/passwd  -t drichnerdisney/ollama:v1 --arch 0 --force
 Welcome to Layerslayer 

[*] Carve mode: extracting /etc/passwd from drichnerdisney/ollama:v1

Fetching manifest for drichnerdisney/ollama:v1...
Found 37 layer(s). Searching for /etc/passwd...

Scanning layer 1/37: sha256:5a7813e071bfa...
  Layer size: 29,754,290 bytes
  Downloaded: 65,536B -> Decompressed: 301,679B -> Entries: 111
  FOUND: /etc/passwd (888 bytes) at entry #111

Done! File saved to: apps\loot\etc\passwd
Stats: Downloaded 65,536 bytes of 29,754,290 byte layer (0.2%) in 0.86s
```
- Carving remains fast: Carving a /etc/shadow file from a 16 gig container with 37 layer images can happen in under 1 second (0.8ms)