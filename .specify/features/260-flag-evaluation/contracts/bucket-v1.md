# Rollout bucket v1 contract

Published so the gateway, tests or a future service can reproduce the same
assignment (D-260-3). Normative source: R-260-9.

## Algorithm

Inputs, in this order: flag key, tenant id, subject kind (`tenant` or
`user`), subject id (the tenant id for `tenant`, the verified user id for
`user`).

1. For each input: encode as UTF-8 bytes `b`; append `uint32_be(len(b))`, then `b`.
2. `d = SHA-256(all appended bytes)`.
3. `v = uint32_be(d[0..4])`.
4. `bucket = floor(v * 10000 / 2^32)`, an integer in `[0, 10000)`.
   In C#: `(int)(((ulong)v * 10_000) >> 32)`.

## Variant selection

Walk `weights` in stored order with a running start `s = 0`. Select the
first entry with `s ≤ bucket < s + weight`, then `s += weight`. Weights
total 10 000, so exactly one entry matches.

## Reference vectors

| flag key   | tenant id | kind     | subject id     | bucket |
| ---------- | --------- | -------- | -------------- | ------ |
| `weighted` | `active`  | `user`   | `fixture-user` | 2238   |
| `weighted` | `active`  | `tenant` | `active`       | 6125   |
| `é`        | `a`       | `user`   | `bc`           | 1826   |
| `é`        | `ab`      | `user`   | `c`            | 8203   |

The last two rows differ only at a field boundary and exist to catch an
implementation that omits the length prefix. The values are carried from the
existing reference suite and must be re-confirmed by the independent
in-test implementation before they are frozen (plan O-6).

## Versioning

`rollout.version = 1` selects this algorithm. Any change to the encoding,
hash or scaling is a new version; v1 output never changes.
