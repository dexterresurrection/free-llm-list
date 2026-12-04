# free-llm-list

A daily list of **free tiers of LLM APIs that work with your own personal key** (plus the few providers that officially
allow keyless use). It is gathered once a day from open feeds, filtered by fixed rules and probed with a single keyless
`GET <base>/models` request. Nothing here is a recommendation to sign up anywhere; always read the provider's own terms.

- `data/free-llm.json` — today's list:
  - `candidates` — services not yet in the Vice AI catalog; `ready_for_review: true` when two feeds agree (or a feed verified
    it at the provider) and the endpoint answers; `relay_watch: true` — listed as an unverified relay, grey at best;
  - `known` — services already in the Vice AI catalog (`grey: true` — kept in its hidden grey list);
  - `rejected` — what we do not take, with the reason;
  - `feed_events` — recent "new / no longer free" events from the feeds.
- `data/openrouter-free.json` — OpenRouter models whose price is 0 (from its public models API).
- `report.md` — the same, readable. `history/` — daily snapshots (90 days).

**What we do not take:** models with removed safety (abliterated/uncensored), ads injected into answers, relays and resellers
of other vendors' models, "free" closed models (Claude, GPT, …) offered by intermediaries, shared coding-plan subscriptions,
account or key pools, reverse-engineered web sessions, one-time trial credits presented as free tiers.

A service enters the Vice AI catalog only after its terms and limits are checked at the provider itself; this list only
prepares candidates. Updated by a scheduled job outside GitHub (no Actions).

## Sources
| Feed | URL | Licence |
|---|---|---|
| Free-LLM (free-llm.com) | https://github.com/nejib1/Free-LLM — `data/providers.json`, `FREE-TIER-CHANGELOG.md` | MIT — see NOTICE.md |
| awesome-free-llm-apis | https://github.com/mnfst/awesome-free-llm-apis | CC0-1.0 |
| awesome-ai-gateway (relay watch-list only) | https://github.com/cuihuan/awesome-ai-gateway | CC0-1.0 |
| OpenRouter models API | https://openrouter.ai/api/v1/models | OpenRouter terms; only public model ids and prices |

---

**По-русски.** Ежедневный список бесплатных тарифов API языковых моделей по своему ключу (и тех немногих, кто официально
разрешает доступ без ключа): кандидаты из открытых лент, отбор по правилам и одна проверка `GET /models` без ключа.
В каталог Vice AI сервис попадает только после проверки условий и лимитов у самого провайдера.
