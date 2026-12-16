# Contributing

Thanks for helping keep **awesome-skydive** accurate.

## What we list

Works that **actually use OpenAI Skydive** (ChatGPT macOS computer control): demos, tutorials, prompts/voice commands, reviews, failure reports, and open tools that target the same job.

## What we reject

- NSFW or exploitative content
- Pure reposts / quote-RTs with no added demo
- Wish-posts ("when will it launch for me")
- Projects only "inspired by" Skydive that never used it
- Links to video.twimg.com or decorative play-badge markers (GitHub visitors get Unauthorized)
- Crediting or linking other Skydive awesome-lists as sources in the README

## Entry fields

Edit data/works.jsonl (one JSON object per line), then run:

    python3 scripts/build_readme.py

Required: id, title, url, author_handle, author_url, category, description_en (and description_zh when you can), date (YYYY-MM-DD), kind.

Optional: title_zh, url_zh, prompt, preview (https still image), preview_gif, demo_url, likes.

## Verification

Open the original URL yourself. Prefer primary posts. For X, keep https://x.com/<user>/status/<id>.

## License

By contributing, you agree the catalog text is CC0. Linked works stay with their authors.
