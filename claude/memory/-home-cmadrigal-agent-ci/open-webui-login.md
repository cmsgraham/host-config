---
name: open-webui-login
description: Open WebUI ("Local", :8080) login is efactura01@gmail.com; password is not stored anywhere - only a DB reset recovers it
metadata:
  type: reference
---
Open WebUI runs as `open-webui.service` on :8080 (WEBUI_NAME=Local), data in `~/.open-webui/webui.db`.
Accounts (both admin, created 2026-09-18): `efactura01@gmail.com` (the user's) and `verify@example.com` (setup test).
Passwords are bcrypt hashes and were never written in any session (checked 2026-11-24 and 2026-12-04).
Recovery = back up webui.db, write a new bcrypt hash, restart the service. Offered twice; the user has not yet
said yes - do not reset without their OK.
