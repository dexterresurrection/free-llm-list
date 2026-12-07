# Монитор бесплатных моделей — 2026-12-07

Ленты: nejib1 ok, nejib1-changelog ok, mnfst ok, openrouter ok, relays ok

## Новые кандидаты, готовые к проверке (12)

| Сервис | Base URL | Бесплатно | Лимиты | Без ключа | Ленты | /models |
|---|---|---|---|---|---|---|
| AI Horde (OpenAI-compatible front) | https://oai.aihorde.net/v1 | truly_free | Queue-based; anonymous requests have the lowest priority, registered users earn  |  | nejib1 | open |
| AMD Radeon Cloud (Token Factory) | https://developer.amd.com.cn/radeon/api/v1 | truly_free | 20 RPM per account, 30 RPM per API key, 120 RPM per IP, 8 concurrent requests pe |  | nejib1 | key |
| AxForge | https://api.axforge.ai/v1 | truly_free | 120 calls/minute per key for each kind of call; 1 concurrent call on free accoun |  | mnfst, nejib1 | key |
| FreeInference | https://freeinference.org/v1 | truly_free | Not published ("generous quota"; HTTP 429 when rate-limited); No published daily |  | nejib1 | open |
| VLM Run Gateway | https://gateway.vlm.run/v1/openai | trial_credits | Anonymous: 10/min, 30/hr per IP; with free key: 240/min, 10,000/hr; Anonymous: 1 | да | nejib1 | open |
| Hanzo AI | https://api.hanzo.ai/v1 | truly_free | See provider; 50 requests/day (provider's published figure) |  | nejib1 | open |
| Inferbase | https://api.inferbase.ai/v1 | truly_free | 100 managed requests per day; $0.50 of managed model usage per day; 5,000 reques |  | nejib1 | open |
| Inpherio | https://inpherio.co.uk/v1 | truly_free | Up to 50 calls/hour per model (each model has its own limit); one free request a |  | mnfst, nejib1 | open |
| Zro (MoonMath) | https://zro.moonmath.ai/v1 | truly_free | Daily usage allowance (amount not published); Resets every day (Flash models onl |  | nejib1 | key |
| OrcaRouter | https://api.orcarouter.ai/v1 | truly_free | 10 RPM without top-up (Hy4 preview: 50 RPM); 50 requests/day without top-up (Hy4 |  | nejib1 | open |
| Plugsky | https://api.plugsky.com/v1 | truly_free | 30 RPM; 500 requests/day (about 100/day for accounts created from 2 Nov 2026) |  | nejib1 | open |
| Routeway | https://api.routeway.ai/v1 | truly_free | 5 RPM on :free models; 200 requests/day |  | nejib1 | open |

## Остальные новые (одна лента без проверки, адрес не отвечает или непроверенный релей): 7

- IBM watsonx.ai (Lite plan) — https://us-south.ml.cloud.ibm.com/ml/v1/text/chat?version=2025-02-11 (nejib1, /models: http-405)
- Kiosapi.id — https://api.kiosapi.id/v1 (nejib1, /models: open)
- LLMTR — https://llmtr.com/v1 (nejib1, /models: open; в списке непроверенных релеев — только серый)
- Moark (Gitee AI) — https://api.moark.com/v1 (nejib1, /models: open)
- NLP Cloud — https://api.nlpcloud.io/v1 (nejib1, /models: http-404)
- SenseNova (SenseTime) — https://token.sensenova.cn/v1 (nejib1, /models: key)
- SimpleLLM — https://api.simplellm.eu/v1 (nejib1, /models: key)

## У нас в сером списке, а ленты считают бесплатным — перепроверить

- Hetzner Inference API (hetzner): 10 requests, 4M input / 100K output tokens per 60s (per API key); No daily cap published (free while the API is experimental); a Hetzner account with billing details is required and Hetzner may ask for a card or ID to verify it

## OpenRouter: бесплатные модели

Есть у сервиса, нет у нас: google/gemma-4-26b-a4b-it:free, google/lyria-3-clip-preview, google/lyria-3-pro-preview, liquid/lfm-3-1.7b:free, nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free, nvidia/nemotron-3.5-lightning:free, openrouter/free, particle-ai/particle-1:free, recursive/flint-v1.1:free, scaledown/toolcall:free, stealth/tinsel-alpha, ~recursive/flint-latest:free

Есть у нас, бесплатно у сервиса больше нет: —

## Отказы (15)

- AetherComputee — «бесплатные» закрытые модели у посредника
- AIHubMix (free models) — решено раньше: перепродавец; бесплатные маршруты похожи на раздачу подписок coding plan (разбор 04.12.2026)
- Cerebrium — разовый пробный объём, а не постоянный бесплатный тариф
- CheapLLM — решено раньше: бета закончилась, с 09.12 платно, оператор не указан (разбор 04.12.2026)
- Dahl Inference — разовый пробный объём, а не постоянный бесплатный тариф
- HPC-AI Model APIs — разовый пробный объём, а не постоянный бесплатный тариф
- Kado — реклама в ответах
- LLM7.io — решено раньше: условия LLM7 запрещают встраивание и перепродажу без письменного разрешения; бесплатного доступа без ключа больше нет (проверено 04.12.2026)
- Regolo.ai — разовый пробный объём, а не постоянный бесплатный тариф
- Replicate — разовый пробный объём, а не постоянный бесплатный тариф
- Sail Research — разовый пробный объём, а не постоянный бесплатный тариф
- Tencent Cloud TokenHub — разовый пробный объём, а не постоянный бесплатный тариф
- AMD Token Lab — разовый пробный объём, а не постоянный бесплатный тариф
- UncensoredLabs — снятые защиты модели
- Voyage AI (embeddings & rerankers) — разовый пробный объём, а не постоянный бесплатный тариф

Монитор только готовит список. В подписанный каталог сервис попадает после проверки условий и лимитов у самого провайдера.
