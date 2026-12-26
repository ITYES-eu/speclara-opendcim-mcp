# Verify and install RC1

Use a fresh directory. From the [RC1 release](https://github.com/ITYES-eu/speclara-opendcim-mcp/releases/tag/v2026.12.27-rc1), download the ZIP or MCPB plus its matching .sha256 and .minisig files. Also download release-manifest.json and its .sha256 and .minisig files. Authenticate the [ITYES public key](https://speclara.com/security/ityes-speclara.pub) using the [verification guide](https://speclara.com/security) and save it as ityes-speclara.pub.

Run the following checks on macOS with Minisign installed. For MCPB, change the last extension on the first line to .mcpb. Stop on any failure.

```sh
package=speclara-opendcim-readonly-2026.12.27-rc1.zip
for f in release-manifest.json "$package"; do
  shasum -a 256 -c "$f.sha256" || break
  minisign -Vm "$f" -p ityes-speclara.pub || break
done
```

Confirm that the package SHA-256 matches the corresponding entry in the verified manifest. Only continue if all checks passed.

## Prepare the lab

Follow the [first-run instructions](release/2026.12.27-rc1/README.md#first-run) in a new directory. You need Docker Compose and internet access during setup. Use only synthetic credentials. Expect `TOTAL plugin 52 skills 25` before connecting a client.

For MCPB, prepare a separate extracted copy first. Use a compatible host with Node.js 22.6–22.x or 24.x. Set `SPECLARA_LAB_DIR` to the absolute path of the prepared directory containing rc1.sh. See the [client instructions](release/2026.12.27-rc1/INSTALL-ITYES.md) for all formats.

Exit the client before stopping the lab. Running `sh rc1.sh down` discards its temporary database.
