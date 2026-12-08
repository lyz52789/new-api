# State: Token123 new-api Fork

**Updated:** 2026-11-18

## Project Reference

See: `.planning/PROJECT.md`

**Core value:** 所有模型上架、供应商接入和上游同步都必须保证价格、扣费、路由和回滚路径可验证。
**Current focus:** Phase 0: Project Intelligence Baseline

## Current Facts

- 2026-11-18（PST）两款君の星辰 Gemini 模型 `gemini-4-neon-c-ep`、`gemini-4-argon-c-ep-h` 已上架 Google 分类，每款有 7 条 premium 路由，每次 ¥0.242。公网调用分别对应日志 126019、126020，各实扣 121000 quota。[上架与回退记录](incidents/gemini-neon-argon-h-20261118/result.md)
- CodeGraph is initialized for `/Users/lyz/new-api`.
- GSD is being initialized as a brownfield project.
- Production `/home/ubuntu/new-api` baseline recorded in BytePlus docs: `a5bf5181`.
- Local repo HEAD at setup time: `e4093f4a5`.
- Official upstream remote `quantum/main` was fetched and compared during BytePlus video research.
- Current confirmed upstream gap: `origin/main..quantum/main = 254 commits`.
- 2026-11-16: 上游君的星辰三个按次 gemini 模型已上架 Token123 生产（gemini-4-hydrogen-c-ep/p、gemini-3.8-flash-c-anti；ModelPrice 0.704/0.2816/0.132，渠道 9，premium，目录 id 82-84；E2E 计费 176000/70400/33000 全部验证通过）。记录与回退 SQL 见 `.planning/incidents/gemini-rollout-20261116/`。
- 2026-11-16（第二批）: gemini-4-argon-c-ep / gemini-4-carbon-c-ep 已上架 Token123 生产（上游实测一口价 0.13/0.11 元/次 × 2.2 → ModelPrice 0.572/0.484，premium 实付 0.286/0.242 元/次，渠道 9，premium，目录 id 87/88；E2E 计费 143000/121000 验证通过）。上游 argon 目录 `model_price:0.16` 为展示字段，实际计费 0.13。记录与回退 SQL 见 `.planning/incidents/gemini-rollout2-20261116/`。
- 2026-11-16（key 扩容）: gemini key 扩容完成——上游君的星辰 7 枚 key 全模型混用（渠道 9 旧 key + 2 枚未绑旧 key + 4 枚新 key `token123-gemini-1…4`；上游令牌数已达上限，只能再建 4 枚，后续加 key 需先删旧 token）。新建 6 渠道 centeros-gemini-02…07（id 66-71，type 1，https://ai.centos.hk，premium，p10/w0，auto_ban 1，各承载 5 个已上架 gemini 模型）+ 30 条 abilities，每模型 7 条启用路径随机负载均衡；渠道 9 保持不变。E2E：6 渠道 admin 测试全通过，公网计费 176000/143000/121000/70400 与 premium 定价精确吻合。备份表 `token123_change_log.token123_gemini_key_expansion_20261116`，记录与回退 SQL 见 `.planning/incidents/gemini-key-expansion-20261116/`。

## Active Work

- Gemini 按次上架遗留：① 渠道 9 的 gemini-3.1-pro 已被上游下架（调用 503），是否移除待用户决定；② 上游 gemini 分组仍有未上架模型（如 gemini-4-argon-c-ep-h 0.11/次），可复用 gemini-rollout2 流程；③ gemini-3.8-flash-c-anti 2026-11-17 UTC 起上游全量故障（君的星辰 sssvip 组无可用渠道，ch9 与 6 个新渠道全路径 503），待观察恢复，期间该模型对客户不可用；④ gemini-4-hydrogen-c-p 上游偶发慢，非流式长生成可能触发 Cloudflare 524，客户端建议用流式。
- BytePlus ModelArk Dola/Seedance pricing and rollout documentation lives under `/Users/lyz/Documents/Rush/docs/token123/byteplus-modelark-resale/`.
- Current safe direction for Seedance video: transplant minimal upstream video billing patches, then上架通用海外版模型；do not split low-price resolution aliases yet.

## Guardrails

- Do not revert unrelated user edits in the working tree.
- Do not run production SQL or restart production without explicit authorization.
- Do not copy official China-oriented video price table into BytePlus overseas pricing.
- Do not use `CompletionRatio`/`CacheRatio` as primary video billing controls.
- Do not allow upstream patches, pricing sync, or tiered billing changes to alter existing sold group ratios or model prices.

## Next Steps

1. Finish `.planning/codebase/` mapper outputs.
2. Re-run GSD status/progress once Phase 0 files exist.
3. Use CodeGraph before editing video billing code.
4. Open a scoped branch for upstream video patch transplant.

---
*Last updated: 2026-07-01 after CodeGraph/GSD initialization*
