# n8n AI Video & Bulk Image Factory Templates (2026)

Ready-to-import **n8n workflow JSON templates** for automated faceless shorts, AI storytelling pipelines, and high-volume e-commerce image generation using **Seedance 2.0**, **Seedream 5.5**, **Wan 3.0**, and **GPT-Image-2.6 Async**.

## Included Workflows & Unit Cost Estimates

| Workflow File | Pipeline | Est. Cost per Asset (via Tudou API US Node) |
| :--- | :--- | :--- |
| [`workflows/seedream-to-seedance-shorts.json`](workflows/seedream-to-seedance-shorts.json) | Prompt Batch → `seedream-5.5-async` Keyframe → `seedance-2.0-fast` 5s Video | **~$0.12 / 5s HD clip** ($0.017 keyframe + $0.105 video) |
| [`workflows/bulk-ecommerce-gpt-image-2.6.json`](workflows/bulk-ecommerce-gpt-image-2.6.json) | SKU List → Batched `gpt-image-2.6-async` Studio Shots (5 req/batch) | **~$0.0021 / image** (~$2.10 per 1,000 SKUs) |

*(Costs reflect December 2026 pricing at `1 USD ≈ 7.20 RMB`. You can swap the `URL` in the HTTP Request node to any OpenAI-compatible multimodal gateway.)*

---

## Setup in 3 Minutes

1. **Import JSON into n8n**
   - In n8n, open a new workflow → click the `...` menu → **Import from File** → choose a JSON file from `workflows/`.
2. **Configure HTTP Header Auth Credential**
   - Create a **Header Auth** credential in n8n:
     - **Name:** `Authorization`
     - **Value:** `Bearer sk-your-api-key`
   - Need an API key with access to Seedance 2.0, Wan 3.0, Seedream 5.5, and GPT-Image-2.6 without Chinese corporate KYC? Sign up at **[https://api-us.ai-tudou.net/sign-up](https://api-us.ai-tudou.net/sign-up)** and verify the exact async polling endpoint in the dashboard **Docs / 文档** tab.
3. **Swap Models Anytime**
   - Want even lower video cost? Change `seedance-2.0-fast` to `seedance-2.0-mini` (~$0.0125/sec) or `minimax-h3` (~$0.007/req).
   - Need 4K product shots with up to 14 reference images? Change `gpt-image-2.6-async` to `gemini-3.1-flash-image-preview-async` (~$0.0108/req).

## License

MIT
