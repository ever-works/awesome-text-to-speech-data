## Overview

MartLLM is a hosted model marketplace reached over the Model Context Protocol, with endpoints that are also OpenAI- and Anthropic-compatible. Its speech shelf is 42 models from providers such as Cartesia (Sonic 3), ByteDance (Seed Speech) and Canopy Labs (Orpheus), priced per 1,000 characters and listed alongside chat, image, video and music. A `quote` tool returns the price of one call before it runs, and the keyless public endpoint carries only `get_model`, `list_models` and `quote`, so listing and pricing need no account. Generation needs a Bearer API key.

## Pricing

Paid. Billed per call with no free tier, only a one-off signup credit. Prices differ per offer: the same model is resold by several providers at different rates, and a failed request costs nothing.

## Links

- Website: <https://martllm.com/models?type=speech>
- Docs: <https://martllm.com/docs/mcp>
