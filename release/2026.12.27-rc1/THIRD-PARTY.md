# Third-party materials

The setup script downloads [openDCIM](https://github.com/opendcim/openDCIM/tree/4f66a78fa96cfecb03061fa287be108ba124287a) separately. Its [README](https://github.com/opendcim/openDCIM/blob/4f66a78fa96cfecb03061fa287be108ba124287a/README.md) identifies [GNU GPL version 3](https://www.gnu.org/licenses/gpl-3.0.html). The source archive is checked against source.sha256. It is not shipped in these bundles. Setup creates a local database configuration and temporary initialization SQL using a ConnectorID correction and conditional column additions. The local adapter communicates with the PHP API over HTTP.

Docker resolves the WordPress PHP base image, MariaDB and Node separately using digests in Dockerfile and compose.yaml. WordPress is not launched. Their respective software licenses apply.

The unchanged agent_plugin_1_0.zip carries licenses/PROVENANCE.md, licenses for the MCP server and core, Ajv, Zod and content-type, and bin/*.LEGAL.txt including fast-uri notices. After setup inspect work/stage.*/opendcim-inventory-sandbox/ for those files. The original MCP license text describes its MIT and Apache transition. The ITYES terms do not replace these third-party notices. Client applications and model weights are not included.
