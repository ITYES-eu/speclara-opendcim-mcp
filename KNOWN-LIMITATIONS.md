# RC1 limitations

- Synthetic openDCIM 26.02 inventory only. Parameterized routes support ID 1. Measurements are examples, not live readings.
- The rack calculation checks continuous vertical space only. It cannot establish physical installation safety, cooling, weight or power capacity.
- Use one lab and one stdio client at a time. The tested platform was macOS on Apple silicon. Linux and desktop MCPB import have not been verified.
- Skills are optional. Tool choice and answers depend on the client and model. See [qualification results](release/2026.12.27-rc1/QUALIFICATION.md) for observed routing and calculation errors.
- Model inference is separate from the local lab. A cloud model can receive your prompts and tool results. Never use real credentials or facility data in examples.
