# Changelog

All notable changes to this repository are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The API version (`v1`) is in the base URL; this file tracks the documentation and examples.

## [Unreleased]

### Added

- Shop keys: `delivered_by` (`relay` or `agency`) and `agency_name` in estimates and in the create response. A shop that delivers with its partner agency gets the agency's price and drivers.
- Errors `OUTSIDE_AGENCY_ZONE`, `NO_DELIVERY_ZONES`; `AGENCY_CREDITS_REQUIRED` for shop keys.
- Agency keys: `delivery_collection` on `GET /packages` and `GET /packages/{tracking_code}`: what the agency driver collected at handover (delivery fee and, on cash on delivery orders, food or products) and how (`cash`, `momo`, `payment_link`). `null` until recorded.

## [1.0.0] - 2026-10-29

### Added

- OpenAPI 3.0 description of the Relay API v1, with production and sandbox servers and webhook payloads.
- Guides: authentication, shop checkout flow, sandbox (English and French), webhooks, errors, limits.
- curl walkthroughs for shop and agency keys.
- Webhook signature verifiers for Node.js, PHP and Python, tested against a shared test vector.
- Postman collection.

[1.0.0]: https://github.com/didavie/relay-api/releases/tag/v1.0.0
