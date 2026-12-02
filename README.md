# SillyTavern

LLM Frontend for Power Users

## Resources

- GitHub: <https://github.com/SillyTavern/SillyTavern>
- Docs: <https://docs.sillytavern.app/>
- Discord: <https://discord.gg/sillytavern>
- Reddit: <https://reddit.com/r/SillyTavernAI>

## GitHub Codespaces

This fork includes a devcontainer so you can run SillyTavern in a cloud Codespace.

1. On this repository, click **Code** > **Codespaces** > **Create codespace on release** (or open [codespaces.new/nomorelockeddoors773733-dotcom/SillyTavern](https://codespaces.new/nomorelockeddoors773733-dotcom/SillyTavern)).
2. Wait for the container to finish (`npm install` runs automatically).
3. In the terminal, start the server with `./start.sh` (or `bash start.sh`). If the forwarded page cannot connect, start with `./start.sh --listen` or `node server.js --listen`.
4. Open the forwarded **SillyTavern** port **8000**. Keep this port **private** so the Codespace URL is not public on the internet.

Official docs warn against exposing SillyTavern to the open internet with public port forwarding. GitHub also gives each account a limited number of free Codespaces hours each month.

### If the page is blocked or the server will not start

SillyTavern defaults to `listen: false` and `whitelistMode: true` in `config.yaml` (created in the repo root after the first run; do not edit `default/config.yaml`). Codespaces port forwarding may need a looser listen/whitelist setup:

- After the first start, edit `config.yaml` and set `listen: true`.
- Either add the connecting IP shown in the server console to `whitelist`, or set `whitelistMode: false`.
- If you disable whitelist mode while `listen` is true, enable another access-control method (for example `basicAuthMode: true` with a username and password). Otherwise the server may refuse to start.
- If you see host-header warnings, you can allow Codespaces URLs by enabling `hostWhitelist` and adding `.app.github.dev` to `hostWhitelist.hosts`.

See the [Linux/macOS install guide](https://docs.sillytavern.app/installation/linuxmacos/) and [remote connections](https://docs.sillytavern.app/usage/remoteconnections/) docs for details. Docker is also supported ([Docker install](https://docs.sillytavern.app/installation/docker/)), but is not required inside a Codespace.

## License

AGPL-3.0
