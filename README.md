# Mithil Maske

**Applied AI · Multimodal learning · Agentic systems**

I build and evaluate neural networks on consumer hardware, prototype tools that bring them into real workflows, and publish the code and experiments behind them.

[Portfolio](https://www.mithilmaske.com/) · [Hugging Face](https://huggingface.co/Mithil-AI) · [Medium](https://medium.com/@mithilmaske) · [LinkedIn](https://www.linkedin.com/in/mithil-maske/)

## Featured projects

<table>
  <tr>
    <td width="30%" align="center" valign="middle"><img src="assets/quadembed.svg" width="216" alt="Four modalities converge into one shared embedding space" /></td>
    <td valign="top">
      <h3><a href="https://github.com/mithilai/QuadEmbed">QuadEmbed</a></h3>
      <p>Text, image, audio, and video in one 768-dimensional embedding space. Projection heads trained on a single 8 GB RTX 4060 laptop GPU.</p>
      <p><strong>81.1% Recall@10</strong> on Flickr8k image–text retrieval · <strong>2.69 GB</strong> reported peak VRAM</p>
      <p><a href="https://huggingface.co/Mithil-AI/quadembed-nano">Weights</a> · <a href="https://pypi.org/project/quadembed/">PyPI</a> · <a href="https://doi.org/10.5281/zenodo.24620103">Report</a> · <a href="https://medium.com/@mithilmaske/i-built-a-multimodal-embedding-model-from-scratch-on-an-rtx-4060-text-image-audio-and-video-ab1fef04f1cd">Write-up</a></p>
    </td>
  </tr>
  <tr>
    <td width="30%" align="center" valign="middle"><img src="assets/seal.svg" width="216" alt="A feedback loop that generates, tests, and learns from fine-tuning data" /></td>
    <td valign="top">
      <h3><a href="https://github.com/mithilai/SEAL">SEAL</a></h3>
      <p>A single-file implementation of self-adapting language models. The model writes fine-tuning data, tests it, and learns from the edits that improve its answers.</p>
      <p><strong>ReST-EM with LoRA</strong> · Runs on a GPU with <strong>8 GB VRAM</strong> or falls back to CPU</p>
      <p><a href="https://arxiv.org/abs/2506.10943">Original paper</a> · <a href="https://doi.org/10.5281/zenodo.24554263">Report</a> · <a href="https://medium.com/@mithilmaske/how-i-implemented-self-adapting-language-models-with-lora-and-qlora-on-an-rtx-4060-3d7e16a4d19e">Write-up</a></p>
    </td>
  </tr>
  <tr>
    <td width="30%" align="center" valign="middle"><img src="assets/stair.svg" width="216" alt="A highlighted path through a trie to a valid document section title" /></td>
    <td valign="top">
      <h3><a href="https://github.com/mithilai/stair-toc-retrieval">STAIR</a></h3>
      <p>A generative retriever that returns document section titles. Trie-constrained decoding limits the model’s output to valid titles.</p>
      <p><strong>Mistral-7B with QLoRA</strong> · Fine-tuned in <strong>5 GB VRAM</strong></p>
      <p><a href="https://doi.org/10.5281/zenodo.24539949">Report</a> · <a href="https://medium.com/@mithilmaske/i-built-stair-from-scratch-a-retriever-that-returns-section-names-not-chunk-ids-22882a7b4cd8">Write-up</a></p>
    </td>
  </tr>
</table>

## Research

- **[QuadEmbed: Training Multimodal Embeddings on an RTX 4060](https://doi.org/10.5281/zenodo.24620103)**<br/>An adaptation of Jina AI’s GELATO architecture. Seven image–text retrieval experiments with frozen Jina v5 Text Nano, SigLIP 2, and Whisper large-v3 encoders.
- **[Self-Adapting Language Models on an RTX 4060](https://doi.org/10.5281/zenodo.24554263)**<br/>A reproduction of SEAL’s knowledge-incorporation loop using two LoRA adapters on a frozen 4-bit Llama 3.2 1B. The share of helpful edits rose from **24% to 38%** and fell to **14%** by round ten.
- **[Reconstructing STAIR Without Released Artifacts: A Small-Scale Reproduction and Benchmark Audit](https://doi.org/10.5281/zenodo.24539949)**<br/>Trie-constrained decoding produced **0.00% invalid titles**. The benchmark audit found that up to **21.8%** of one book’s test questions cited missing sections.

[All reports on Zenodo](https://zenodo.org/search?q=metadata.creators.person_or_org.identifiers.identifier%3A%220009-0004-5628-9808%22) · [ORCID 0009-0004-5628-9808](https://orcid.org/0009-0004-5628-9808)

## Selected work

- **[VisionCore MCP](https://github.com/mithilai/visioncore-mcp)** — Webcam vision for Claude Desktop with local inference through Ollama and a five-minute recent-history window. [Write-up](https://medium.com/@mithilmaske/giving-claude-eyes-building-a-world-aware-agent-with-model-context-protocol-and-local-vision-5c1ecedc01c4)
- **[GForge](https://github.com/mithilai/gforge-python)** — A managed global Git hook that blocks commits containing detected credentials. [PyPI](https://pypi.org/project/gforge-python/)<br/><sub>Python port. Original design and detection engine by Gaurang Joshi, Shrey Tandel and Dwij Acharya.</sub>
- **[Spread-Spectrum Watermarking](https://github.com/mithilai/spread-spectrum-watermark)** — A Python implementation for embedding and detecting media watermarks, with experiments that show where detection breaks down. [Write-up](https://medium.com/@mithilmaske/spread-spectrum-watermarking-the-invisible-signature-in-your-audio-video-7f3f5805cba7)
- **[YOLOv8 License Plate Detector](https://huggingface.co/Mithil-AI/yolov8-license-plate-detector)** — An edge-ready detector exported to Keras, TFLite, and Core ML.

[Browse all repositories](https://github.com/mithilai?tab=repositories)

<details>
<summary>Technical focus and tools</summary>

**Focus** · Multimodal video, real-time transcription, edge vision, document intelligence, agentic automation, and media forensics

**Modeling** · Python, PyTorch, TensorFlow, Transformers, PEFT, KerasCV, ONNX

**Agents and infrastructure** · MCP, Ollama, CrewAI, LangChain, n8n, FastAPI, Docker

**Product** · TypeScript, React, Next.js, Tailwind CSS, Firebase, Vercel, Supabase

**Install from PyPI** · `pip install quadembed` or `pip install gforge-python`

</details>

## Writing and videos

### Recent articles on Medium

<table>
<!-- BLOG:START --><tr><td width="24%"><a href="https://medium.com/@mithilmaske/what-is-jev-typesafes-system-one-model-explained-b0a4d98ec263?source=rss-8d19d7c20101------2"><img src="https://miro.medium.com/v2/resize:fill:320:180/1*LUoBnZ7vLT0lDXW76EwSfA.png" width="160" alt="What Is Jev? TypeSafe’s System One Model, Explained" /></a></td><td><a href="https://medium.com/@mithilmaske/what-is-jev-typesafes-system-one-model-explained-b0a4d98ec263?source=rss-8d19d7c20101------2"><b>What Is Jev? TypeSafe’s System One Model, Explained</b></a><br/><sub>September 26, 2026</sub></td></tr>
<tr><td width="24%"><a href="https://medium.com/@mithilmaske/i-built-stair-from-scratch-a-retriever-that-returns-section-names-not-chunk-ids-22882a7b4cd8?source=rss-8d19d7c20101------2"><img src="https://miro.medium.com/v2/resize:fill:320:180/1*an2MOipClTKWT0cJXvkiXg.png" width="160" alt="I Built STAIR From Scratch: A Retriever That Returns Section Names, Not Chunk IDs" /></a></td><td><a href="https://medium.com/@mithilmaske/i-built-stair-from-scratch-a-retriever-that-returns-section-names-not-chunk-ids-22882a7b4cd8?source=rss-8d19d7c20101------2"><b>I Built STAIR From Scratch: A Retriever That Returns Section Names, Not Chunk IDs</b></a><br/><sub>September 20, 2026</sub></td></tr>
<tr><td width="24%"><a href="https://medium.com/@mithilmaske/i-built-a-multimodal-embedding-model-from-scratch-on-an-rtx-4060-text-image-audio-and-video-ab1fef04f1cd?source=rss-8d19d7c20101------2"><img src="https://miro.medium.com/v2/resize:fill:320:180/1*9vhlEBVsNRjjnca1cvmLag.png" width="160" alt="I Built a Multimodal Embedding Model From Scratch on an RTX 4060 (Text, Image, Audio, and Video…" /></a></td><td><a href="https://medium.com/@mithilmaske/i-built-a-multimodal-embedding-model-from-scratch-on-an-rtx-4060-text-image-audio-and-video-ab1fef04f1cd?source=rss-8d19d7c20101------2"><b>I Built a Multimodal Embedding Model From Scratch on an RTX 4060 (Text, Image, Audio, and Video…</b></a><br/><sub>August 22, 2026</sub></td></tr>
<tr><td width="24%"><a href="https://medium.com/@mithilmaske/how-i-implemented-self-adapting-language-models-with-lora-and-qlora-on-an-rtx-4060-3d7e16a4d19e?source=rss-8d19d7c20101------2"><img src="https://miro.medium.com/v2/resize:fill:320:180/1*5U84buHTJDej_tPj6xg6ww.png" width="160" alt="How I implemented Self-Adapting Language Models with LoRA and QLoRA on an RTX 4060" /></a></td><td><a href="https://medium.com/@mithilmaske/how-i-implemented-self-adapting-language-models-with-lora-and-qlora-on-an-rtx-4060-3d7e16a4d19e?source=rss-8d19d7c20101------2"><b>How I implemented Self-Adapting Language Models with LoRA and QLoRA on an RTX 4060</b></a><br/><sub>July 25, 2026</sub></td></tr>
<!-- BLOG:END -->
</table>

[More on Medium](https://medium.com/@mithilmaske)

### Recent videos

<table><tr><!-- YOUTUBE:START --><td align="center" width="33%"><a href="https://www.youtube.com/shorts/putYabKPHhw"><img src="https://img.youtube.com/vi/putYabKPHhw/hqdefault.jpg" width="100%"/></a><br/><a href="https://www.youtube.com/shorts/putYabKPHhw"><b>I Built STAIR: AI Search That Returns Real Section Names #shorts</b></a></td><td align="center" width="33%"><a href="https://www.youtube.com/watch?v=eBeUKFJUwGk"><img src="https://img.youtube.com/vi/eBeUKFJUwGk/hqdefault.jpg" width="100%"/></a><br/><a href="https://www.youtube.com/watch?v=eBeUKFJUwGk"><b>n8n Beginner Tutorial Build Your First Automation Workflow</b></a></td><td align="center" width="33%"><a href="https://www.youtube.com/watch?v=j5ncEWpeVd4"><img src="https://img.youtube.com/vi/j5ncEWpeVd4/hqdefault.jpg" width="100%"/></a><br/><a href="https://www.youtube.com/watch?v=j5ncEWpeVd4"><b>How to Self Host n8n on Your Computer Using Docker Beginner Guide | Part - 2</b></a></td><!-- YOUTUBE:END --></tr></table>

[More on YouTube](https://www.youtube.com/@mithilmaske)

## Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mithilai/mithilai/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/mithilai/mithilai/output/github-contribution-grid-snake.svg" />
  <img alt="Animated snake tracing my GitHub contribution calendar" src="https://raw.githubusercontent.com/mithilai/mithilai/output/github-contribution-grid-snake.svg" />
</picture>

## Get in touch

I’m open to research collaborations and applied AI work.

[Email](mailto:mithilm21@gmail.com) · [Book a call](https://calendly.com/mithilm21/30min) · [LinkedIn](https://www.linkedin.com/in/mithil-maske/) · [Meet MIRA on my portfolio](https://www.mithilmaske.com/) · [Instagram](https://www.instagram.com/mithilmaske/)
