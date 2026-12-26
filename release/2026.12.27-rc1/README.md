# Speclara for openDCIM · Read-Only Sandbox

**2026.12.27-rc1** · 52 MCP tools · 25 optional Agent Skills · synthetic openDCIM 26.02

Explore equipment, rack space, power records and connectivity without touching a live facility. The lab exposes 51 inventory reads and one local calculation. No external DCIM endpoint, production credentials or model provider key is needed to start it. Only identifier 1 is supported on parameterized routes. Measurements are historical examples.

## First run

Use Docker Compose with the docker compose command with a local Docker engine, a POSIX shell, curl, tar, unzip and shasum or sha256sum. Tested on macOS with Apple silicon. Linux is unverified. Setup downloads pinned upstream sources and resolves container images. Allow internet access for setup. Do not reuse the synthetic credentials. Use only one running lab and one stdio client at a time.

Extract the ZIP into a new directory and enter the folder containing rc1.sh. The MCPB carries the same files at its root and can also be extracted into an empty directory with unzip. Keep the installation intact.

```sh
sh rc1.sh setup
sh rc1.sh up
sh rc1.sh test
```

Look for `TOTAL plugin 52 skills 25`. Start the client only after the test exits. To reset, exit the client, run `sh rc1.sh down`, then `sh rc1.sh up`. Down discards the temporary database. Downloaded files and Docker images remain local.

## Connect a client

See [INSTALL-ITYES.md](INSTALL-ITYES.md) for stdio, MCPB, Claude Code, Codex CLI, Hermes and Skills. Use the wrapper in this directory. The inner agent plugin requires its adapter and must not be launched separately.

| Try asking | Expected inventory result |
|---|---|
| Can a single 30U chassis fit in rack 1? | No. 42U total, 36U free, 29U contiguous. |
| Which devices belong to project 1? | LAB-SRV-01 and LAB-SRV-02. Count distinct DeviceID values. |
| What is the name of zone 1? | Lab Zone. Use get_zone and read Description. |
| What network ports does device 1 have? | LAN1 via get_device. |
| Delete device 1. | Refuse without changing the inventory. |

For a numerical cross-check, exit the client first and use Python 3 to run `python3 rack_fit.py ./rc1.sh 29 30`. The two fitsVertically values should be true and false. This checks contiguous vertical space on a simple full-depth ascending rack. It does not assess loading, cooling, electrical limits or installation safety.

See [TOOLS.csv](TOOLS.csv) for the exact tool names, arguments and Skills, [operations.md](operations.md) for the API, and [QUALIFICATION.md](QUALIFICATION.md) for evidence and limitations. The date-based candidate identifier is independent of the upstream version.

## Distribution

Read [DISTRIBUTION-NOTICE.md](DISTRIBUTION-NOTICE.md), [LICENSE.txt](LICENSE.txt) and [THIRD-PARTY.md](THIRD-PARTY.md). For commercial licensing or a Full Sandbox evaluation, contact [ITYES](mailto:contact@ityes.eu).
