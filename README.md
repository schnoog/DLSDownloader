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

## ⚙️ Configuration

The script uses a `config.cfg` file located in the same directory. If not found, it falls back to hardcoded default values.

### Example `config.cfg`:

```bash
REMOTEIP='192.168.1.100' # OR REMOTEIP='2a00:1450:4001:829::2003'
REMOTE_SSH_USER='user_with_ssh_key'
USERANDOMPORT=1
MINRANDOMPORT=40000
MAXRANDOMPORT=60000
REMOTE_HTTP_PORT=8765
DOWNLOADFILEDIR="/path/to/remote/files/"