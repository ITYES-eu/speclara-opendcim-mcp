<a href="https://speclara.com/integrations/opendcim-mcp-server"><img src="./assets/speclara.svg" width="68" height="68" alt="Speclara"></a>

# Speclara MCP server for openDCIM

Before you commit to a data center expansion, find out what can stay in place, what may need to move and which connections your team must verify. Speclara lets an AI agent bring together project assignments, equipment locations, rack capacity, network ports and power records from openDCIM for a single change review.

[Talk to ITYES](https://speclara.com/integrations/opendcim-mcp-server#license) about adapting the workflow to your inventory, access rules and approval process.

**Read-Only Sandbox · 2026.12.27-rc1 · openDCIM 26.02**  
Run 52 MCP tools and 25 optional Agent Skills against synthetic data in a local Docker lab. No live facility or production credentials are needed.

[Signed RC1 packages](https://github.com/ITYES-eu/speclara-opendcim-mcp/releases/tag/v2026.12.27-rc1) · [Setup and verification](INSTALL.md) · [Known limitations](KNOWN-LIMITATIONS.md) · [Commercial enquiries](https://speclara.com/integrations/opendcim-mcp-server#license)

## Start here

1. Download the signed **ZIP** or **MCPB** from the release. GitHub’s automatic source archives contain documentation only.
2. [Verify the checksums and Minisign signatures](INSTALL.md) before extracting or importing anything.
3. [Prepare the local lab](release/2026.12.27-rc1/README.md#first-run) for either format. Importing the MCPB alone does not start Docker.
4. [Connect one client](release/2026.12.27-rc1/INSTALL-ITYES.md) over stdio. The guide covers Claude Code, Codex CLI, Hermes and optional Skills.

## Prepare a change review

> We plan to expand project 1. List its devices and cabinets, flag duplicate inventory records and check the largest continuous opening in rack 1. For device 1, summarise the recorded network and power connections. Separate confirmed facts from missing data and list what the site team needs to verify before placing an order.

The sample rack has 36U free across two openings. The largest is 29U, so the planned 30U chassis needs another location or a revised layout. Recorded power and port data still need on-site confirmation.

## Individual checks

- Which network ports are listed for device 1?
- What is the name of zone 1?
- Which devices are assigned to project 1?

[Tool inventory](release/2026.12.27-rc1/TOOLS.csv) · [Operations](release/2026.12.27-rc1/operations.md) · [Test results](release/2026.12.27-rc1/QUALIFICATION.md) · [Security reporting](SECURITY.md)

## Licensing and support

The ITYES integration and documentation use [PolyForm Noncommercial 1.0.0](release/2026.12.27-rc1/LICENSE.txt). See the [distribution notice](release/2026.12.27-rc1/DISTRIBUTION-NOTICE.md) and [third-party licences](release/2026.12.27-rc1/THIRD-PARTY.md).

For commercial use beyond those permissions, [contact ITYES](mailto:contact@ityes.eu) for a separate written licence. A Full Sandbox evaluation is available by request and is separate from this read-only release.

Developed by [ITYES IT FACTORY S.R.L.](https://ityes.eu/speclara) · Independent integration for openDCIM.
