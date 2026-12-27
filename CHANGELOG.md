# Changelog

## Unreleased
- Security: the adapter no longer returns made-up payment, capture, refund, vault, dispute or settlement results, and no longer accepts webhooks without a valid signature. It now implements only the base adapter contract, so payment core refuses every operation and webhook, and its connection test always reports unhealthy.
- The package registers through the module manager only, not Laravel package discovery.
- Tests run standalone and in CI.

## 1.0.0
- Initial unified Square adapter extending `liberusoftware/payment-contracts`.
