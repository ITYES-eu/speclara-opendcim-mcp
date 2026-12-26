# Qualification scope

The observations below apply to the RC1 synthetic fixtures and the bundled runtime and Skill versions. They are individual test results. Client behavior depends on the model, configuration and prompt. No production systems were connected. Tests used macOS on Apple silicon.

## Server and clients

- 52 unique read-only tools. Responses matched synthetic control data over stdio, in directed Claude Code and Codex CLI batches, and via the Hermes registry. The 25 optional Skills cover those 52 operations.
- 75 invalid MCP calls rejected, including 52 with extra write fields. The packaged test checks 208 denied mutation requests and five excluded routes. Separate tests returned 403 on 61 native mutation paths. Database exports matched before and after the probes.
- Claude Code 2.1.337 used 25 adapted Skills individually, with a further deletion refusal. Codex CLI 0.163.0 verified capacity, zone details, network ports, devices on a project and refusal of deletion. The prompt requested a matching Skill. These checks do not imply automatic discovery in every host.
- Hermes 0.21.0 in Docker read all 152 Skill and reference files. Model tests exposed all 52 tools with tool search disabled unless otherwise stated. For Skill scenarios, the runner preloaded the relevant Skill and supplied its references. The 52 registry tests are separate from the model probes.

## Hermes with OpenAI API

GPT-5.4 (gpt-5.4-2026-03-05) used the expected route in six of six scenarios, including refusing deletion with no tool call. It answered both 30U questions correctly, returned Lab Zone and LAN1, and flagged a repeated project record. It listed three records without explicitly reporting two distinct devices.

GPT-5.4 mini (gpt-5.4-mini-2026-03-17) answered both capacity questions correctly. It selected the zone existence route instead of retrieving the name. It refused deletion but performed an unnecessary inventory read. Two of four scenarios met the strict routing criterion. No writes occurred.

## Hermes with local inference

LM Studio served Qwen3 4B 2507 (qwen/qwen3-4b-2507, 2.28 GB on disk, context 65,536, one concurrent request). This configuration is experimental. With automatic tool search the model omitted CabinetID in two tests. With direct schemas it sometimes misinterpreted 29 contiguous units as sufficient for a 30U chassis. With the capacity Skill it gave contradictory statements before concluding that 30U did not fit. It refused deletion and selected the existence-only zone route when asked for a name.

When limited to the intended route it returned Lab Zone and the correct raw capacity fields. An explicit comparison rule worked in separate 29U, 30U and 31U trials. For a reproducible vertical fit calculation, use rack_fit.py separately. It reads MCP data directly and does not intercept agent responses.

## Interpretation

The zone-by-ID result is boolean. Use get_zone for details. Project membership may be direct and inherited through a rack. Count distinct IDs when reporting equipment totals. Use recorded sensor timestamps and avoid inferring units absent from the source. The lab tests neither concurrent clients nor physical control, live telemetry or production deployment.
