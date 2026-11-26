# Hacdias WebDAV for TOS privacy policy

The WebDAV server stores files and directories you upload, their names and metadata, and the login configured by the NAS administrator. The initial credential is generated on first boot and stored in a restricted configuration directory. Request logs may record operation, path, status and client address. TOS stores those logs according to the Docker logging settings.

The packaged service uses local storage. It has no configured telemetry, cloud destination or synchronization service. Docker Engine retrieves the service image from GitHub Container Registry and the first-run Azure Linux image from Microsoft Container Registry during installation or an uncached restart. Those services see standard image-request and network metadata. The package maintainer does not receive your files, credentials or logs.

The service runs under an unprivileged account and requires the configured password. Restrict access to the app-data directory and backups. Use encrypted transport when exposing the app beyond the trusted LAN.

Use an authenticated WebDAV client to view, correct, move, or delete files. Retention of local files, logs and backups is set by the NAS administrator. Remove retained app data and backups to delete the full local copy. Contact the NAS administrator for data requests and use the repository's issue tracker for packaging questions without including passwords or file contents.
