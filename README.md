# Fastest Log Secret Redactor: Mask PII & Keys

[![make.fun competition](https://make.fun/badge/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f.svg)](https://make.fun/competitions/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f)
[![rank](https://make.fun/badge/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f/Saripudin7/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f/rank.svg)](https://make.fun/competitions/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f)
[![reward](https://make.fun/badge/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f/Saripudin7/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f/reward.svg)](https://make.fun/competitions/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f)

Node program (`main.mjs`, entered via `main.ts`) that reads the one log file
in `/input/<id>.in` and writes `/output/<id>.out` with every API key, email
address and 16-digit card sequence replaced by `[KEY]`, `[EMAIL]` and
`[CARD]` — in that exact order, each pass seeing the previous pass's output —
and every other byte left exactly as it was. The whole file is read once as
latin1 (a 1:1 byte mapping; the patterns name ASCII only) and the three
compiled global regexes run over it, so non-ASCII text, CR LF line ends and a
missing final newline all survive byte for byte.
