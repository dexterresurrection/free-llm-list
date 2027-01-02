# Монитор бесплатных моделей — 2027-01-02

Ленты: nejib1 ok, nejib1-changelog ok, mnfst ok, openrouter ok, relays ok

## Новые кандидаты, готовые к проверке (24)

| Сервис | Base URL | Бесплатно | Лимиты | Без ключа | Ленты | /models |
|---|---|---|---|---|---|---|
| AetherComputee | https://api.aethercomputee.com/v1 | truly_free | 5 RPM, 5 concurrent requests; 5M tokens per day (claimed manually in the console |  | nejib1 | open |
| AI API 🆕 | https://aiapi.network/v1 | truly_free | 20 requests per minute, 4 concurrent requests per account; Daily budget shared b |  | nejib1 | key |
| AMD Radeon Cloud (Token Factory) | https://developer.amd.com.cn/radeon/api/v1 | truly_free | 20 RPM per account, 30 RPM per API key, 120 RPM per IP, 8 concurrent requests pe |  | nejib1 | key |
| dl.new | https://api.dl.new/v1 | truly_free | No per-minute limit published; standard route (providers measured at 60 tok/s or |  | mnfst, nejib1 | key |
| AxForge | https://api.axforge.ai/v1 | truly_free | 120 calls/minute per key for each kind of call; 1 concurrent call on free accoun |  | mnfst, nejib1 | key |
| CLoD | https://api.clod.io/v1 | truly_free | Not published for the free tier; 50 text requests, 5 images and 3 videos per day |  | mnfst, nejib1 | open |
| LG EXAONE | https://api.exaone.ai/v1 | truly_free | Not published: each answer gives your limits in its headers; Not published; high |  | nejib1 | key |
| FLOPMesh | https://api.flopmesh.com/v1 | truly_free | 30 requests/min and 4 concurrent requests per key (provider-stated) |  | mnfst, nejib1 | open |
| FreeInference | https://freeinference.org/v1 | truly_free | Not published ("generous quota"; HTTP 429 when rate-limited); No published daily |  | nejib1 | open |
| VLM Run Gateway | https://gateway.vlm.run/v1/openai | trial_credits | Anonymous: 10/min, 30/hr per IP; with free key: 240/min, 10,000/hr; Anonymous: 1 | да | nejib1 | key |
| InferDex | https://inferdex.dev/v1 | listed |  |  | mnfst | open |
| Inola | https://api.inola.ai/v1 | truly_free | Not specified; Not specified |  | nejib1 | key |
| Inpherio | https://inpherio.co.uk/v1 | truly_free | Up to 20 calls/hour per model (each model shows its own limit); one free request |  | mnfst, nejib1 | open |
| KRAFTON Raon | https://raon-api.krafton.ai/v1 | truly_free | Requests and tokens per minute, shown only in the console |  | nejib1 | key |
| Zro (MoonMath) | https://zro.moonmath.ai/v1 | truly_free | Daily usage allowance (amount not published); Resets every day (Flash models onl |  | nejib1 | key |
| Munito AI | https://api.munito.ai/inference/v1 | truly_free | 2.5 to 20 requests/minute depending on the model (2.5 on DeepSeek V4.1 Flash 121 |  | nejib1 | open |
| NexRoute | https://nexroute.run/v1 | truly_free | 1 request per second per key, one request at a time; 20 requests and 10,000 toke |  | nejib1 | open |
| OrcaRouter | https://api.orcarouter.ai/v1 | truly_free | 10 RPM without top-up; 50 requests/day without top-up, reset at 00:00 UTC |  | nejib1 | open |
| Plugsky | https://api.plugsky.com/v1 | truly_free | 30 RPM; 500 requests/day (about 100/day for accounts created from 2 Nov 2026) |  | nejib1 | open |
| Reflection AI | https://api.reflection.ai/openai/v1 | truly_free | Requests and tokens per minute, shown in the headers of each answer; Daily allow |  | nejib1 | key |
| Routeway | https://api.routeway.ai/v1 | truly_free | 5 RPM on :free models; 200 requests/day |  | nejib1 | open |
| TensorNet App | https://api.tensornet.app/v1 | truly_free | 6 requests/minute, 2 concurrent per person; 200 requests/day per person (3,000/d |  | nejib1 | open |
| TokenRouter | https://api.tokenrouter.com/v1 | truly_free | Not published; can vary by account |  | nejib1 | key |
| Vaaya | https://vaaya.ai/api/llm/v1 | truly_free | 30 requests per minute; 200,000 tokens per day, shared across free models |  | mnfst, nejib1 | open |

## Остальные новые (одна лента без проверки, адрес не отвечает или непроверенный релей): 9

- IBM watsonx.ai (Lite plan) — https://us-south.ml.cloud.ibm.com/ml/v1/text/chat?version=2025-02-11 (nejib1, /models: http-405)
- deRouter — https://api.derouter.app/v1 (mnfst, /models: other)
- EdgeOne Makers Models — https://ai-gateway.edgeone.link/v1 (nejib1, /models: http-404)
- Heli — https://getheli.ru/v1 (nejib1, /models: key; в списке непроверенных релеев — только серый)
- Kiosapi.id — https://api.kiosapi.id/v1 (nejib1, /models: open)
- LLMTR — https://llmtr.com/v1 (nejib1, /models: open; в списке непроверенных релеев — только серый)
- Moark (Gitee AI) — https://api.moark.com/v1 (nejib1, /models: open)
- SenseNova (SenseTime) — https://token.sensenova.cn/v1 (nejib1, /models: key)
- SimpleLLM — https://api.simplellm.eu/v1 (nejib1, /models: key)

## OpenRouter: бесплатные модели

Есть у сервиса, нет у нас: google/gemma-4-26b-a4b-it:free, google/lyria-3-clip-preview, google/lyria-3-pro-preview, google/lyria-4, liquid/lfm-3-1.7b:free, nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free, nvidia/nemotron-3.5-lightning:free, openrouter/free, particle-ai/particle-1:free, prime-intellect/intellect-4:free, recursive/flint-v1.1:free, scaledown/toolcall:free, z-ai/glm-5.3:free, ~recursive/flint-latest:free, ~z-ai/glm-latest:free

Есть у нас, бесплатно у сервиса больше нет: —

## Отказы (25)

- Adaption — разовый пробный объём, а не постоянный бесплатный тариф
- Architect Inference — разовый пробный объём, а не постоянный бесплатный тариф
- AIHubMix (free models) — решено раньше: перепродавец; бесплатные маршруты похожи на раздачу подписок coding plan (разбор 04.12.2026)
- Ant Digital DTMaaS — разовый пробный объём, а не постоянный бесплатный тариф
- Anti-Refusal — снятые защиты модели
- BF16 — снятые защиты модели
- Arka (BuildItOmi) — разовый пробный объём, а не постоянный бесплатный тариф
- Coze — «бесплатные» закрытые модели у посредника
- Dahl Inference — разовый пробный объём, а не постоянный бесплатный тариф
- Hackrouter — снятые защиты модели
- HPC-AI Model APIs — разовый пробный объём, а не постоянный бесплатный тариф
- Inferbase — разовый пробный объём, а не постоянный бесплатный тариф
- Infercom — разовый пробный объём, а не постоянный бесплатный тариф
- Kado — реклама в ответах
- LLM7.io — решено раньше: условия LLM7 запрещают встраивание и перепродажу без письменного разрешения; бесплатного доступа без ключа больше нет (проверено 04.12.2026)
- OpenCSG — разовый пробный объём, а не постоянный бесплатный тариф
- Regolo.ai — разовый пробный объём, а не постоянный бесплатный тариф
- Replicate — разовый пробный объём, а не постоянный бесплатный тариф
- Sail Research — разовый пробный объём, а не постоянный бесплатный тариф
- Tencent Cloud TokenHub — разовый пробный объём, а не постоянный бесплатный тариф
- AMD Token Lab — разовый пробный объём, а не постоянный бесплатный тариф
- TrueOpen — снятые защиты модели
- UncensoredAI — снятые защиты модели
- UncensoredLabs — снятые защиты модели
- Voyage AI (embeddings & rerankers) — разовый пробный объём, а не постоянный бесплатный тариф

Монитор только готовит список. В подписанный каталог сервис попадает после проверки условий и лимитов у самого провайдера.
