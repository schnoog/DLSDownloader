# DLSDownloader

**DLSDownloader** is a Bash script designed to **download files from a remote server** more efficiently than using traditional SCP or SFTP methods. It achieves this by temporarily starting a lightweight PHP HTTP server (`php -S`) on the remote host and using `wget` to fetch the desired files over HTTP.

---

## 📦 Features

- Connects via SSH to the remote server and starts a temporary PHP web server.
- Lists files in a specified remote directory.
- Filters available files using a search term.
- Supports:
  - Directory structure recreation
  - Output to a specific directory
  - Optional confirmation prompts
  - Debugging output
  - Listing-only mode (no download)
- Handles both IPv4 and IPv6.
- Cleans up the remote PHP server even on fatal errors.
- Handles non-TTY output (disables color codes when redirected).
- Supports `~` expansion in output path.

---
## ❓ Why?

Because waiting is boring, and we're not living in the 90s anymore.

Ever tried downloading files over SFTP and felt like watching paint dry?

> ⚡ **SFTP download speed:** ~25 MB/s  
> 🚀 **HTTP download speed:** ~112 MB/s

Yep, you read that right. HTTP is over **4x faster** in this case!

So instead of sipping coffee between downloads, **DLSDownloader** says:
> “What if we just spin up a tiny PHP web server on the remote box, serve the files over HTTP, and grab them with `wget` like absolute champions?”

No need to install fancy file servers or mess with NGINX configs. Just PHP. Just SSH. Just speed.

It’s a hacky little life hack for sysadmins, tinkerers, and anyone who likes their downloads fast and their scripts clever.

---

## ⚙️ Configuration

The script uses a `config.cfg` file located in the same directory. If not found, it falls back to hardcoded default values.

### Example `config.cfg`:

```bash
REMOTEIP='192.168.1.100' #  OR REMOTEIP='2a00:1450:4001:829::2003'
REMOTE_SSH_USER='user_with_ssh_key'
USERANDOMPORT=1
MINRANDOMPORT=40000
MAXRANDOMPORT=60000
REMOTE_HTTP_PORT=8765
DOWNLOADFILEDIR="/path/to/remote/files/"
```

REMOTEIP: IP address of the remote server (IPv4 or IPv6).  
REMOTE_SSH_USER: SSH user with access rights and permissions to run PHP.  
USERANDOMPORT: Use a random port (1) or a fixed one (0).  
MINRANDOMPORT/MAXRANDOMPORT: Port range for random port selection.  
REMOTE_HTTP_PORT: Fixed port (used only if USERANDOMPORT=0).  
DOWNLOADFILEDIR: Remote directory where files to download are located (must end with a /).  

### 🧪 Usage

```bash
DLSDownloader [options] SearchTerm
```

**Options**

- -y : No confirmation prompt before downloading.
- -d : Recreate remote directory structure locally.
- -o <path> : Output directory for downloaded files (supports ~).
- -v : Enable debug output.
- -l : List matching files only; don't download.
- -h : Show help.

### ✅ Examples

- List all .zip files:
```bash
DLSDownloader -l .zip
```
- Download all .log files into ~/downloads/logs with directory structure:
```bash
DLSDownloader -y -d -o ~/downloads/logs .log
```
- Debug mode with confirmation:
```bash
DLSDownloader -v -l .txt
```

### 🔒 Requirements
- **Local machine:**
  - bash
  - ssh access with key-based authentication
  - wget
  - screen (used to manage the remote server session)

- **Remote server:**
  - Must support PHP CLI (php -S)
  - Must allow executing find and php (php-cli is enough)



### 📜 License

This project is licensed under the GNU GPLv3.