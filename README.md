# Badlaav

**Every version of an advert should make the same promise.**

Badlaav checks the promises in a multilingual video advert. It finds every language version that says something different from the current original. After approval, it re-voices only the wrong lines.

> **Status:** planning. The code is not written yet.

## Example

The English advert changes its cashback from ₹500 to ₹750.

| Fact in the current original | Hindi version | Kannada version |
|---|---|---|
| Cashback is ₹750 | Outdated: says ₹500 | Outdated: says ₹500 |
| First 500 customers | Match | Match |
| Up to 50% off | Contradiction: says 50% off all products | Match |

The cashback must change, but the limit of 500 customers must not. Badlaav compares what each number means, not only the number.

## Planned flow

```
Upload → Transcribe → List the facts → Compare → Approve → Re-voice → Check again
          Saaras       Sarvam 105B     plain code           Bulbul
```

## Requirements

Read the [product requirements document](docs/Badlaav-PRD.pdf).

## API key

1. Copy `.env.example` to `.env`.
2. Add your Sarvam API key to `.env`.

Git ignores `.env`, so the key stays on your computer.

---

Built for the Sarvam AI Year-End Hackathon, December 2026. Track: Open Initiative.
