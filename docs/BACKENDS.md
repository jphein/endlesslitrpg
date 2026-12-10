# endlesslitrpg — outside backends

Tiered backlog of every outside source or service this project talks to (rule: every project with outside sources keeps this file).
Status: live · planned · idea. Account/plan: what it needs. Caveats: rights/terms. Token: the credential the call needs (name the vault item or the kind, never a value). Token-less by: a route that needs no credential, or "unclear".

| tier | backend | what for | account / plan | caveats | status | Token | Token-less by |
|---|---|---|---|---|---|---|---|
| real API | Azure AI Speech TTS (Dragon HD voices; voice list) | narration and cast voices for chapters (`azure:` voice refs) | unclear; config read from ~/.config/speech-to-cli/config.json (crates/litrpg-tts/src/azure.rs:332) | unclear; README.md:31 lists Azure DragonHD as a first-class engine | live (crates/litrpg-tts/src/azure.rs:438, :901, :1144) | AZURE_SPEECH_KEY env var, or the key in ~/.config/speech-to-cli/config.json (crates/litrpg-tts/src/azure.rs:358); .gitignore:19 names Vaultwarden, no item name | none in repo; the sherpa-onnx engine is local and a different route (README.md:31, README.md:80) |

## Where this came from

- Azure AI Speech TTS: crates/litrpg-tts/src/azure.rs:332 (config path), :358 (AZURE_SPEECH_KEY), :438 (synthesis endpoint), :901 (voices list endpoint), :1144 (SSML request header); README.md:31; litrpg.toml:52 (optional azure: ref); .gitignore:19

Skeleton written 2026-12-10 from the repo's own files only; unclear cells are for the owner.
