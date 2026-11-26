# Hacdias WebDAV for TOS 7

This package runs the upstream WebDAV 5.17.3 server and supports x86_64 and aarch64. It provides file browsing, uploads and downloads from WebDAV clients.

1. Install the appropriate package and start it in App Center. The service listens at `http://<NAS-IP>:19213/`.
2. In Docker Manager, find the `webdav` service and inspect the host directory mounted at `/var/lib/tos-hacdias-webdav`. As the NAS administrator, read the `tos` account's generated password from `config/settings.json` within that host directory.
3. Connect with a WebDAV client using `tos` and the generated password. Upload a file, then download and open it. The browser endpoint also offers a read-only directory view after sign-in.

The service uses HTTP Basic authentication. Use it on a trusted LAN or put it behind an HTTPS reverse proxy before connecting from another network. Refer to the upstream proxy instructions so that WebDAV COPY and MOVE requests keep the proper destination path.

WebDAV files live in `files/` under the TOS app-data directory. Settings and credentials are in the separate `config/` directory. Stop the app before backing up or editing its configuration, then restart it. Save any required data before uninstalling. To remove all local copies, delete any retained app data and backups after uninstalling.

[Privacy policy](PRIVACY.md) · [Upstream documentation and MIT license](https://github.com/hacdias/webdav/tree/v5.17.3)
