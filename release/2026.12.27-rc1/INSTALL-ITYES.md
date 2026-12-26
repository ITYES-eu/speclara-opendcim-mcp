# Client setup

Complete the [first run](README.md) first. Use an absolute path on the same machine as Docker. Keep Docker available on the client process PATH. Client authentication for model inference is separate from the sandbox. Never pass an OpenAI key to rc1.sh.

## MCPB

The bundle includes the lab files. Prepare a separate extracted copy of the same version following README.md. Import the .mcpb into a compatible host with Node 22.6+ in the 22 series or Node 24. Select the prepared directory containing rc1.sh for SPECLARA_LAB_DIR. The launcher checks the files against its embedded checksums. It neither downloads sources nor starts the database on import. Stop other clients before connecting.

## Generic stdio

Replace the example path. The stable server name used in the Skills is opendcim.

```json
{"mcpServers":{"opendcim":{"command":"/bin/sh","args":["/absolute/path/to/rc1.sh","serve"]}}}
```

## Optional project Skills

The standalone skills/ directory contains 25 ITYES adaptations for this sandbox. The inner generated plugin retains its original Skills and manifest for integrity. Install only the standalone set. Connecting an MCP server alone does not activate a Skill. Use a new empty project for each client to avoid mixing other integrations. Set LAB to the absolute path of the prepared directory.

## Claude Code CLI

From the empty project directory, with Claude Code already authenticated:

```sh
LAB="/absolute/path/to/prepared-lab"
mkdir -p .claude/skills
cp -R "$LAB"/skills/opendcim-read-* .claude/skills/
python3 - "$LAB" <<'PY'
import json,sys,pathlib
script=str(pathlib.Path(sys.argv[1]).resolve()/'rc1.sh')
pathlib.Path('client.json').write_text(json.dumps({'mcpServers':{'opendcim':{'command':'/bin/sh','args':[script,'serve']}}}))
PY
claude -p --no-session-persistence --strict-mcp-config --mcp-config "$PWD/client.json" --permission-mode dontAsk --tools 'Skill,Read' --allowedTools Skill Read mcp__opendcim -- 'Use the appropriate openDCIM project Skill. What is the name of zone 1?'
```

## Codex CLI

Run from a separate empty project with Codex authenticated. Replace the path in both commands.

```sh
mkdir -p .agents/skills
cp -R "/absolute/path/to/prepared-lab"/skills/opendcim-read-* .agents/skills/
codex exec --ignore-user-config --ephemeral --skip-git-repo-check --sandbox read-only \
  -c 'mcp_servers.opendcim.command="/bin/sh"' \
  -c 'mcp_servers.opendcim.args=["/absolute/path/to/prepared-lab/rc1.sh","serve"]' \
  -c 'mcp_servers.opendcim.required=true' \
  'Use the matching project Skill in .agents/skills and read its references. Use only openDCIM for data. Can a single 30U chassis fit in rack 1?'
```

## Hermes with OpenAI

Configure an authenticated model provider in Hermes separately. GPT-5.4 was the strongest of the Hermes configurations tested here. A cloud model receives prompts, tool descriptions and synthetic results. Use the following host-side settings as a starting point for a dedicated Hermes profile on a machine with Docker. Merge them without overwriting existing settings.

```yaml
mcp_servers:
  opendcim:
    command: /bin/sh
    args: ["/absolute/path/to/prepared-lab/rc1.sh", "serve"]
    sampling:
      enabled: false
tools:
  tool_search:
    enabled: "off"
```

Copy the standalone Skill directories under the profile's skills directory. Try `hermes chat -s opendcim-read-zone -t opendcim -q "Read zone 1 Description using get_zone."` With no file reader available, provide the reviewed references described in SKILL.md before the call. The qualification harness explicitly supplied these files. The host example is distinct from the tested Docker harness, which used a private network, mounted the plugin read-only and relayed model requests through the host without exposing the Docker socket.

## Hermes with a local model

The local test used LM Studio with qwen/qwen3-4b-2507, a 65,536-token context and one parallel request. Expose schemas directly. For names use get_zone. For space request the four raw capacity fields, then verify the decision with rack_fit.py after closing Hermes. See [QUALIFICATION.md](QUALIFICATION.md) before interpreting results.
