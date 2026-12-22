# Changelog

## [2.8.0](https://github.com/meteroid-oss/meteroid-go/compare/v2.7.0...v2.8.0) (2026-12-22)


### Bug Fixes

* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#63](https://github.com/meteroid-oss/meteroid-go/issues/63)) ([3845d18](https://github.com/meteroid-oss/meteroid-go/commit/3845d18796a0322ff47bcf70b22f39f3580bed57))

## [2.7.0](https://github.com/meteroid-oss/meteroid-go/compare/v2.6.0...v2.7.0) (2026-12-20)


### Features

* **api:** add `GET /api/v2/customers/{id_or_external_id}/payment-method-options`, `POST /api/v2/customers/{id_or_external_id}/payment-method-setups` ([4cedb8d](https://github.com/meteroid-oss/meteroid-go/commit/4cedb8deb009ab3abbed6c0cbf486cf6996053a5))
* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#61](https://github.com/meteroid-oss/meteroid-go/issues/61)) ([4cedb8d](https://github.com/meteroid-oss/meteroid-go/commit/4cedb8deb009ab3abbed6c0cbf486cf6996053a5))

## [2.6.0](https://github.com/meteroid-oss/meteroid-go/compare/v2.5.0...v2.6.0) (2026-12-17)


### Features

* **api:** update `POST /api/v2/customers/{id_or_external_id}/portal-token` ([0c9c3c8](https://github.com/meteroid-oss/meteroid-go/commit/0c9c3c813795c500a4a4a528c608e634095ccebc))
* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#59](https://github.com/meteroid-oss/meteroid-go/issues/59)) ([0c9c3c8](https://github.com/meteroid-oss/meteroid-go/commit/0c9c3c813795c500a4a4a528c608e634095ccebc))

## [2.5.0](https://github.com/meteroid-oss/meteroid-go/compare/v2.4.0...v2.5.0) (2026-12-17)


### ⚠ BREAKING CHANGES

* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#57](https://github.com/meteroid-oss/meteroid-go/issues/57))
* **api:** `GET /api/v2/webhooks/events`: added `#/components/schemas/InvoiceMarkedUncollectibleEvent` to the `data/items/` response property `oneOf` list for the response status `200`
* **api:** `GET /api/v2/webhooks/events/{id}`: added `#/components/schemas/InvoiceMarkedUncollectibleEvent` to the response body `oneOf` list for the response status `200`

### Features

* **api:** `GET /api/v2/webhooks/events/{id}`: added `#/components/schemas/InvoiceMarkedUncollectibleEvent` to the response body `oneOf` list for the response status `200` ([3fbe00a](https://github.com/meteroid-oss/meteroid-go/commit/3fbe00ab13eba3073ae73a4833e6c6de39da1058))
* **api:** `GET /api/v2/webhooks/events`: added `#/components/schemas/InvoiceMarkedUncollectibleEvent` to the `data/items/` response property `oneOf` list for the response status `200` ([3fbe00a](https://github.com/meteroid-oss/meteroid-go/commit/3fbe00ab13eba3073ae73a4833e6c6de39da1058))
* **api:** update `GET /api/v2/webhooks/endpoints`, `GET /api/v2/webhooks/endpoints/{id}`, `GET /api/v2/webhooks/events`, `GET /api/v2/webhooks/events/{id}`, `PATCH /api/v2/webhooks/endpoints/{id}` and 3 more ([3fbe00a](https://github.com/meteroid-oss/meteroid-go/commit/3fbe00ab13eba3073ae73a4833e6c6de39da1058))
* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#57](https://github.com/meteroid-oss/meteroid-go/issues/57)) ([3fbe00a](https://github.com/meteroid-oss/meteroid-go/commit/3fbe00ab13eba3073ae73a4833e6c6de39da1058))

## [2.4.0](https://github.com/meteroid-oss/meteroid-go/compare/v2.3.0...v2.4.0) (2026-12-17)


### ⚠ BREAKING CHANGES

* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#55](https://github.com/meteroid-oss/meteroid-go/issues/55))
* **api:** `DELETE /api/v2/subscriptions/{id_or_external_id}/schedule/{id}`: api path removed without deprecation
* **api:** `GET /api/v2/subscriptions/{id_or_external_id}/phases`: api path removed without deprecation
* **api:** `GET /api/v2/subscriptions/{id_or_external_id}/schedule`: api path removed without deprecation
* **api:** `POST /api/v2/licenses/{id}/offline`: api path removed without deprecation
* **api:** `POST /api/v2/subscriptions/{id_or_external_id}/phases`: api path removed without deprecation
* **api:** `POST /api/v2/subscriptions/{id_or_external_id}/phases/preview`: api path removed without deprecation

### Features

* **api:** `DELETE /api/v2/subscriptions/{id_or_external_id}/schedule/{id}`: api path removed without deprecation ([92fd6b1](https://github.com/meteroid-oss/meteroid-go/commit/92fd6b1c56990358ab786f4798c38c3bea915c0c))
* **api:** `GET /api/v2/subscriptions/{id_or_external_id}/phases`: api path removed without deprecation ([92fd6b1](https://github.com/meteroid-oss/meteroid-go/commit/92fd6b1c56990358ab786f4798c38c3bea915c0c))
* **api:** `GET /api/v2/subscriptions/{id_or_external_id}/schedule`: api path removed without deprecation ([92fd6b1](https://github.com/meteroid-oss/meteroid-go/commit/92fd6b1c56990358ab786f4798c38c3bea915c0c))
* **api:** `POST /api/v2/licenses/{id}/offline`: api path removed without deprecation ([92fd6b1](https://github.com/meteroid-oss/meteroid-go/commit/92fd6b1c56990358ab786f4798c38c3bea915c0c))
* **api:** `POST /api/v2/subscriptions/{id_or_external_id}/phases/preview`: api path removed without deprecation ([92fd6b1](https://github.com/meteroid-oss/meteroid-go/commit/92fd6b1c56990358ab786f4798c38c3bea915c0c))
* **api:** `POST /api/v2/subscriptions/{id_or_external_id}/phases`: api path removed without deprecation ([92fd6b1](https://github.com/meteroid-oss/meteroid-go/commit/92fd6b1c56990358ab786f4798c38c3bea915c0c))
* **api:** add `DELETE /api/v2/subscriptions/{id_or_external_id}/scheduled-changes/{id}`, `GET /api/v2/subscriptions/{id_or_external_id}/scheduled-changes`, `GET /api/v2/subscriptions/{id_or_external_id}/timeline`, `POST /api/v2/licenses/{id}/sign-offline`, `POST /api/v2/subscriptions/{id_or_external_id}/timeline` and 1 more ([92fd6b1](https://github.com/meteroid-oss/meteroid-go/commit/92fd6b1c56990358ab786f4798c38c3bea915c0c))
* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#55](https://github.com/meteroid-oss/meteroid-go/issues/55)) ([92fd6b1](https://github.com/meteroid-oss/meteroid-go/commit/92fd6b1c56990358ab786f4798c38c3bea915c0c))
* **api:** update the API definitions ([92fd6b1](https://github.com/meteroid-oss/meteroid-go/commit/92fd6b1c56990358ab786f4798c38c3bea915c0c))

## [2.3.0](https://github.com/meteroid-oss/meteroid-go/compare/v2.2.0...v2.3.0) (2026-12-13)


### Bug Fixes

* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#53](https://github.com/meteroid-oss/meteroid-go/issues/53)) ([b79cd52](https://github.com/meteroid-oss/meteroid-go/commit/b79cd52808ee0bf56a0460c3bdf752cdbb744da7))

## [2.2.0](https://github.com/meteroid-oss/meteroid-go/compare/v2.1.0...v2.2.0) (2026-12-11)


### ⚠ BREAKING CHANGES

* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#51](https://github.com/meteroid-oss/meteroid-go/issues/51))
* **api:** `GET /api/v2/metrics`: removed the required property `data/items/counts_money` from the response with the `200` status
* **api:** `GET /api/v2/metrics/{id_or_code}`: removed the required property `counts_money` from the response with the `200` status
* **api:** `GET /api/v2/pricing-pages/{family}`: removed the required property `cards/items/price/levels/counts_money` from the response with the `200` status
* **api:** `GET /api/v2/webhooks/events`: added `#/components/schemas/InvoiceFinalizeFailedEvent` to the `data/items/` response property `oneOf` list for the response status `200`
* **api:** `GET /api/v2/webhooks/events`: removed the required property `data/items/oneOf[#/components/schemas/MetricArchivedEvent]/data/counts_money` from the response with the `200` status
* **api:** `GET /api/v2/webhooks/events`: removed the required property `data/items/oneOf[#/components/schemas/MetricCreatedEvent]/data/counts_money` from the response with the `200` status
* **api:** `GET /api/v2/webhooks/events`: removed the required property `data/items/oneOf[#/components/schemas/MetricUpdatedEvent]/data/counts_money` from the response with the `200` status
* **api:** `GET /api/v2/webhooks/events/{id}`: added `#/components/schemas/InvoiceFinalizeFailedEvent` to the response body `oneOf` list for the response status `200`
* **api:** `GET /api/v2/webhooks/events/{id}`: removed the required property `oneOf[#/components/schemas/MetricArchivedEvent]/data/counts_money` from the response with the `200` status
* **api:** `GET /api/v2/webhooks/events/{id}`: removed the required property `oneOf[#/components/schemas/MetricCreatedEvent]/data/counts_money` from the response with the `200` status
* **api:** 8 more breaking changes

### Features

* **api:** `GET /api/v2/metrics/{id_or_code}`: removed the required property `counts_money` from the response with the `200` status ([b60f310](https://github.com/meteroid-oss/meteroid-go/commit/b60f310e689bc48b26a8cf208a9e28a9c1c7c203))
* **api:** `GET /api/v2/metrics`: removed the required property `data/items/counts_money` from the response with the `200` status ([b60f310](https://github.com/meteroid-oss/meteroid-go/commit/b60f310e689bc48b26a8cf208a9e28a9c1c7c203))
* **api:** `GET /api/v2/pricing-pages/{family}`: removed the required property `cards/items/price/levels/counts_money` from the response with the `200` status ([b60f310](https://github.com/meteroid-oss/meteroid-go/commit/b60f310e689bc48b26a8cf208a9e28a9c1c7c203))
* **api:** `GET /api/v2/webhooks/events/{id}`: added `#/components/schemas/InvoiceFinalizeFailedEvent` to the response body `oneOf` list for the response status `200` ([b60f310](https://github.com/meteroid-oss/meteroid-go/commit/b60f310e689bc48b26a8cf208a9e28a9c1c7c203))
* **api:** `GET /api/v2/webhooks/events/{id}`: removed the required property `oneOf[#/components/schemas/MetricArchivedEvent]/data/counts_money` from the response with the `200` status ([b60f310](https://github.com/meteroid-oss/meteroid-go/commit/b60f310e689bc48b26a8cf208a9e28a9c1c7c203))
* **api:** `GET /api/v2/webhooks/events/{id}`: removed the required property `oneOf[#/components/schemas/MetricCreatedEvent]/data/counts_money` from the response with the `200` status ([b60f310](https://github.com/meteroid-oss/meteroid-go/commit/b60f310e689bc48b26a8cf208a9e28a9c1c7c203))
* **api:** `GET /api/v2/webhooks/events`: added `#/components/schemas/InvoiceFinalizeFailedEvent` to the `data/items/` response property `oneOf` list for the response status `200` ([b60f310](https://github.com/meteroid-oss/meteroid-go/commit/b60f310e689bc48b26a8cf208a9e28a9c1c7c203))
* **api:** `GET /api/v2/webhooks/events`: removed the required property `data/items/oneOf[#/components/schemas/MetricArchivedEvent]/data/counts_money` from the response with the `200` status ([b60f310](https://github.com/meteroid-oss/meteroid-go/commit/b60f310e689bc48b26a8cf208a9e28a9c1c7c203))
* **api:** `GET /api/v2/webhooks/events`: removed the required property `data/items/oneOf[#/components/schemas/MetricCreatedEvent]/data/counts_money` from the response with the `200` status ([b60f310](https://github.com/meteroid-oss/meteroid-go/commit/b60f310e689bc48b26a8cf208a9e28a9c1c7c203))
* **api:** `GET /api/v2/webhooks/events`: removed the required property `data/items/oneOf[#/components/schemas/MetricUpdatedEvent]/data/counts_money` from the response with the `200` status ([b60f310](https://github.com/meteroid-oss/meteroid-go/commit/b60f310e689bc48b26a8cf208a9e28a9c1c7c203))
* **api:** 8 more breaking changes ([b60f310](https://github.com/meteroid-oss/meteroid-go/commit/b60f310e689bc48b26a8cf208a9e28a9c1c7c203))
* **api:** update `GET /api/v2/credit-notes`, `GET /api/v2/credit-notes/{id}`, `GET /api/v2/invoices`, `GET /api/v2/invoices/{id}`, `GET /api/v2/metrics` and 55 more ([b60f310](https://github.com/meteroid-oss/meteroid-go/commit/b60f310e689bc48b26a8cf208a9e28a9c1c7c203))
* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#51](https://github.com/meteroid-oss/meteroid-go/issues/51)) ([b60f310](https://github.com/meteroid-oss/meteroid-go/commit/b60f310e689bc48b26a8cf208a9e28a9c1c7c203))

## [2.1.0](https://github.com/meteroid-oss/meteroid-go/compare/v2.0.0...v2.1.0) (2026-12-11)


### ⚠ BREAKING CHANGES

* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#49](https://github.com/meteroid-oss/meteroid-go/issues/49))
* **api:** `POST webhook:metric.archived`: added the new required request property `data/counts_money`
* **api:** `POST webhook:metric.created`: added the new required request property `data/counts_money`
* **api:** `POST webhook:metric.updated`: added the new required request property `data/counts_money`

### Features

* **api:** `POST webhook:metric.archived`: added the new required request property `data/counts_money` ([aee897c](https://github.com/meteroid-oss/meteroid-go/commit/aee897c87f24c89eef5ebc50746599bdada2b28d))
* **api:** `POST webhook:metric.created`: added the new required request property `data/counts_money` ([aee897c](https://github.com/meteroid-oss/meteroid-go/commit/aee897c87f24c89eef5ebc50746599bdada2b28d))
* **api:** `POST webhook:metric.updated`: added the new required request property `data/counts_money` ([aee897c](https://github.com/meteroid-oss/meteroid-go/commit/aee897c87f24c89eef5ebc50746599bdada2b28d))
* **api:** add `DELETE /api/v2/customers/{id_or_external_id}/payment-methods/{id}` ([aee897c](https://github.com/meteroid-oss/meteroid-go/commit/aee897c87f24c89eef5ebc50746599bdada2b28d))
* **api:** update `DELETE /api/v2/plans/{id_or_code}/draft/term`, `DELETE /api/v2/subscriptions/{id_or_external_id}/schedule/{id}`, `GET /api/v2/coupons`, `GET /api/v2/coupons/{id_or_code}`, `GET /api/v2/metrics` and 112 more ([aee897c](https://github.com/meteroid-oss/meteroid-go/commit/aee897c87f24c89eef5ebc50746599bdada2b28d))
* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#49](https://github.com/meteroid-oss/meteroid-go/issues/49)) ([aee897c](https://github.com/meteroid-oss/meteroid-go/commit/aee897c87f24c89eef5ebc50746599bdada2b28d))

## [2.0.0](https://github.com/meteroid-oss/meteroid-go/compare/v1.1.0...v2.0.0) (2026-12-09)


### ⚠ BREAKING CHANGES

* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#46](https://github.com/meteroid-oss/meteroid-go/issues/46))
* **api:** `POST webhook:invoice.accounting_pdf_generated`: added the new required request property `data/auto_collection`
* **api:** `POST webhook:invoice.closed`: added the new required request property `data/auto_collection`
* **api:** `POST webhook:invoice.consolidated`: added the new required request property `data/auto_collection`
* **api:** `POST webhook:invoice.created`: added the new required request property `data/auto_collection`
* **api:** `POST webhook:invoice.finalized`: added the new required request property `data/auto_collection`
* **api:** `POST webhook:invoice.paid`: added the new required request property `data/auto_collection`
* **api:** `POST webhook:invoice.voided`: added the new required request property `data/auto_collection`

### Features

* **api:** `POST webhook:invoice.accounting_pdf_generated`: added the new required request property `data/auto_collection` ([ab5e017](https://github.com/meteroid-oss/meteroid-go/commit/ab5e0172a2d2974af5a2c1e7ba26a9ac507ea233))
* **api:** `POST webhook:invoice.closed`: added the new required request property `data/auto_collection` ([ab5e017](https://github.com/meteroid-oss/meteroid-go/commit/ab5e0172a2d2974af5a2c1e7ba26a9ac507ea233))
* **api:** `POST webhook:invoice.consolidated`: added the new required request property `data/auto_collection` ([ab5e017](https://github.com/meteroid-oss/meteroid-go/commit/ab5e0172a2d2974af5a2c1e7ba26a9ac507ea233))
* **api:** `POST webhook:invoice.created`: added the new required request property `data/auto_collection` ([ab5e017](https://github.com/meteroid-oss/meteroid-go/commit/ab5e0172a2d2974af5a2c1e7ba26a9ac507ea233))
* **api:** `POST webhook:invoice.finalized`: added the new required request property `data/auto_collection` ([ab5e017](https://github.com/meteroid-oss/meteroid-go/commit/ab5e0172a2d2974af5a2c1e7ba26a9ac507ea233))
* **api:** `POST webhook:invoice.paid`: added the new required request property `data/auto_collection` ([ab5e017](https://github.com/meteroid-oss/meteroid-go/commit/ab5e0172a2d2974af5a2c1e7ba26a9ac507ea233))
* **api:** `POST webhook:invoice.voided`: added the new required request property `data/auto_collection` ([ab5e017](https://github.com/meteroid-oss/meteroid-go/commit/ab5e0172a2d2974af5a2c1e7ba26a9ac507ea233))
* **api:** add `GET /api/v2/dunning-policy`, `GET /api/v2/tenant`, `PATCH /api/v2/dunning-policy`, `PATCH /api/v2/tenant`, `POST /api/v2/credit-notes/{id}/finalize` and 1 more ([ab5e017](https://github.com/meteroid-oss/meteroid-go/commit/ab5e0172a2d2974af5a2c1e7ba26a9ac507ea233))
* **api:** update `GET /api/v2/credit-notes`, `GET /api/v2/credit-notes/{id}`, `GET /api/v2/invoices`, `GET /api/v2/invoices/{id}`, `GET /api/v2/pricing-pages/{family}` and 58 more ([ab5e017](https://github.com/meteroid-oss/meteroid-go/commit/ab5e0172a2d2974af5a2c1e7ba26a9ac507ea233))
* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#46](https://github.com/meteroid-oss/meteroid-go/issues/46)) ([ab5e017](https://github.com/meteroid-oss/meteroid-go/commit/ab5e0172a2d2974af5a2c1e7ba26a9ac507ea233))

## [1.1.0](https://github.com/meteroid-oss/meteroid-go/compare/v1.0.0...v1.1.0) (2026-12-08)


### Features

* **api:** add `DELETE /api/v2/plans/{id_or_code}/entitlements/{id}`, `GET /api/v2/plans/{id_or_code}/entitlements`, `GET /api/v2/plans/{id_or_code}/entitlements/{id}`, `PATCH /api/v2/plans/{id_or_code}/entitlements/{id}`, `POST /api/v2/events/litellm` and 2 more ([0f8f8d4](https://github.com/meteroid-oss/meteroid-go/commit/0f8f8d439cf59c56eaead85d0afb78d47c36f4ee))
* **api:** update `GET /api/v2/coupons`, `GET /api/v2/coupons/{id_or_code}`, `GET /api/v2/pricing-pages/{family}`, `GET /api/v2/test_clock`, `GET /api/v2/webhooks/events` and 12 more ([0f8f8d4](https://github.com/meteroid-oss/meteroid-go/commit/0f8f8d439cf59c56eaead85d0afb78d47c36f4ee))
* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#44](https://github.com/meteroid-oss/meteroid-go/issues/44)) ([0f8f8d4](https://github.com/meteroid-oss/meteroid-go/commit/0f8f8d439cf59c56eaead85d0afb78d47c36f4ee))

## [1.0.0](https://github.com/meteroid-oss/meteroid-go/compare/v0.32.1...v1.0.0) (2026-12-07)


### ⚠ BREAKING CHANGES

* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#39](https://github.com/meteroid-oss/meteroid-go/issues/39))
* **api:** `DELETE /api/v1/connected-accounts/{id}`: api path removed without deprecation
* **api:** `DELETE /api/v1/credit-units/{id}/prices/{currency}`: api path removed without deprecation
* **api:** `DELETE /api/v1/custom-property-definitions/{id}`: api path removed without deprecation
* **api:** `DELETE /api/v1/customers/{id_or_alias}`: api path removed without deprecation
* **api:** `DELETE /api/v1/entitlements/{entitlement_id}`: api path removed without deprecation
* **api:** `DELETE /api/v1/oauth-apps/{id}`: api path removed without deprecation
* **api:** `DELETE /api/v1/plans/versions/{plan_version_id}/minimum`: api path removed without deprecation
* **api:** `DELETE /api/v1/webhooks/endpoints/{endpoint_id}`: api path removed without deprecation
* **api:** `GET /api/v1/addons`: api path removed without deprecation
* **api:** `GET /api/v1/addons/{addon_id}`: api path removed without deprecation
* **api:** 90 more breaking changes

### Features

* **api:** `DELETE /api/v1/connected-accounts/{id}`: api path removed without deprecation ([a93b148](https://github.com/meteroid-oss/meteroid-go/commit/a93b1487c2de0268cc1af3dfa06045b75bb25e4b))
* **api:** `DELETE /api/v1/credit-units/{id}/prices/{currency}`: api path removed without deprecation ([a93b148](https://github.com/meteroid-oss/meteroid-go/commit/a93b1487c2de0268cc1af3dfa06045b75bb25e4b))
* **api:** `DELETE /api/v1/custom-property-definitions/{id}`: api path removed without deprecation ([a93b148](https://github.com/meteroid-oss/meteroid-go/commit/a93b1487c2de0268cc1af3dfa06045b75bb25e4b))
* **api:** `DELETE /api/v1/customers/{id_or_alias}`: api path removed without deprecation ([a93b148](https://github.com/meteroid-oss/meteroid-go/commit/a93b1487c2de0268cc1af3dfa06045b75bb25e4b))
* **api:** `DELETE /api/v1/entitlements/{entitlement_id}`: api path removed without deprecation ([a93b148](https://github.com/meteroid-oss/meteroid-go/commit/a93b1487c2de0268cc1af3dfa06045b75bb25e4b))
* **api:** `DELETE /api/v1/oauth-apps/{id}`: api path removed without deprecation ([a93b148](https://github.com/meteroid-oss/meteroid-go/commit/a93b1487c2de0268cc1af3dfa06045b75bb25e4b))
* **api:** `DELETE /api/v1/plans/versions/{plan_version_id}/minimum`: api path removed without deprecation ([a93b148](https://github.com/meteroid-oss/meteroid-go/commit/a93b1487c2de0268cc1af3dfa06045b75bb25e4b))
* **api:** `DELETE /api/v1/webhooks/endpoints/{endpoint_id}`: api path removed without deprecation ([a93b148](https://github.com/meteroid-oss/meteroid-go/commit/a93b1487c2de0268cc1af3dfa06045b75bb25e4b))
* **api:** `GET /api/v1/addons/{addon_id}`: api path removed without deprecation ([a93b148](https://github.com/meteroid-oss/meteroid-go/commit/a93b1487c2de0268cc1af3dfa06045b75bb25e4b))
* **api:** `GET /api/v1/addons`: api path removed without deprecation ([a93b148](https://github.com/meteroid-oss/meteroid-go/commit/a93b1487c2de0268cc1af3dfa06045b75bb25e4b))
* **api:** 90 more breaking changes ([a93b148](https://github.com/meteroid-oss/meteroid-go/commit/a93b1487c2de0268cc1af3dfa06045b75bb25e4b))
* **api:** update SDKs to Meteroid API v2 2026-12-04 ([#39](https://github.com/meteroid-oss/meteroid-go/issues/39)) ([a93b148](https://github.com/meteroid-oss/meteroid-go/commit/a93b1487c2de0268cc1af3dfa06045b75bb25e4b))
* **api:** update the API definitions ([a93b148](https://github.com/meteroid-oss/meteroid-go/commit/a93b1487c2de0268cc1af3dfa06045b75bb25e4b))

## [0.32.1](https://github.com/meteroid-oss/meteroid-go/compare/v0.32.0...v0.32.1) (2026-12-05)


### Bug Fixes

* require Go 1.24 ([#37](https://github.com/meteroid-oss/meteroid-go/issues/37)) ([bc8a11d](https://github.com/meteroid-oss/meteroid-go/commit/bc8a11d0fcf4ff621d9d7ec6facd6b1977b40466))

## [0.32.0](https://github.com/meteroid-oss/meteroid-go/compare/v0.31.8...v0.32.0) (2026-12-03)


### ⚠ BREAKING CHANGES

* **api:** update SDKs to meteroid 0.1.0 ([#34](https://github.com/meteroid-oss/meteroid-go/issues/34))
* **api:** `GET /api/v1/addons`: added `#/components/schemas/ResetPeriod, subschema #2` to the `data/items/entitlements/items/value/oneOf[#/components/schemas/MeteredEntitlementValue]/reset_period` response property `oneOf` list for the response status `200`
* **api:** `GET /api/v1/addons/{addon_id}`: added `#/components/schemas/ResetPeriod, subschema #2` to the `entitlements/items/value/oneOf[#/components/schemas/MeteredEntitlementValue]/reset_period` response property `oneOf` list for the response status `200`
* **api:** `GET /api/v1/customers/{id_or_alias}/budgets`: api path removed without deprecation
* **api:** `GET /api/v1/customers/{id_or_alias}/entitlements`: added `#/components/schemas/AppCountedEffectiveEntitlementValue, #/components/schemas/CreditBalanceEffectiveEntitlementValue, #/components/schemas/NotEntitledEffectiveEntitlementValue` to the `data/items/value` response property `oneOf` list for the response status `200`
* **api:** `GET /api/v1/entitlements/{entitlement_id}`: added `#/components/schemas/ResetPeriod, subschema #2` to the `value/oneOf[#/components/schemas/MeteredEntitlementValue]/reset_period` response property `oneOf` list for the response status `200`
* **api:** `GET /api/v1/features`: the response property `data/items/feature_type` became optional for the status `200`
* **api:** `GET /api/v1/features`: added `#/components/schemas/FeatureType, subschema #2` to the `data/items/feature_type` response property `oneOf` list for the response status `200`
* **api:** `GET /api/v1/features`: added `#/components/schemas/ResetPeriod, subschema #2` to the `data/items/entitlement/oneOf[#/components/schemas/Entitlement]/value/oneOf[#/components/schemas/MeteredEntitlementValue]/reset_period` response property `oneOf` list for the response status `200`
* **api:** `GET /api/v1/features/{id_or_code}`: the response property `feature_type` became optional for the status `200`
* **api:** `GET /api/v1/features/{id_or_code}`: added `#/components/schemas/FeatureType, subschema #2` to the `feature_type` response property `oneOf` list for the response status `200`
* **api:** 54 more breaking changes

### Features

* **api:** `GET /api/v1/addons/{addon_id}`: added `#/components/schemas/ResetPeriod, subschema [#2](https://github.com/meteroid-oss/meteroid-go/issues/2)` to the `entitlements/items/value/oneOf[#/components/schemas/MeteredEntitlementValue]/reset_period` response property `oneOf` list for the response status `200` ([c010e49](https://github.com/meteroid-oss/meteroid-go/commit/c010e490a29ec573cda54f63c474a7d5a43d508a))
* **api:** `GET /api/v1/addons`: added `#/components/schemas/ResetPeriod, subschema [#2](https://github.com/meteroid-oss/meteroid-go/issues/2)` to the `data/items/entitlements/items/value/oneOf[#/components/schemas/MeteredEntitlementValue]/reset_period` response property `oneOf` list for the response status `200` ([c010e49](https://github.com/meteroid-oss/meteroid-go/commit/c010e490a29ec573cda54f63c474a7d5a43d508a))
* **api:** `GET /api/v1/customers/{id_or_alias}/budgets`: api path removed without deprecation ([c010e49](https://github.com/meteroid-oss/meteroid-go/commit/c010e490a29ec573cda54f63c474a7d5a43d508a))
* **api:** `GET /api/v1/customers/{id_or_alias}/entitlements`: added `#/components/schemas/AppCountedEffectiveEntitlementValue, #/components/schemas/CreditBalanceEffectiveEntitlementValue, #/components/schemas/NotEntitledEffectiveEntitlementValue` to the `data/items/value` response property `oneOf` list for the response status `200` ([c010e49](https://github.com/meteroid-oss/meteroid-go/commit/c010e490a29ec573cda54f63c474a7d5a43d508a))
* **api:** `GET /api/v1/entitlements/{entitlement_id}`: added `#/components/schemas/ResetPeriod, subschema [#2](https://github.com/meteroid-oss/meteroid-go/issues/2)` to the `value/oneOf[#/components/schemas/MeteredEntitlementValue]/reset_period` response property `oneOf` list for the response status `200` ([c010e49](https://github.com/meteroid-oss/meteroid-go/commit/c010e490a29ec573cda54f63c474a7d5a43d508a))
* **api:** `GET /api/v1/features/{id_or_code}`: added `#/components/schemas/FeatureType, subschema [#2](https://github.com/meteroid-oss/meteroid-go/issues/2)` to the `feature_type` response property `oneOf` list for the response status `200` ([c010e49](https://github.com/meteroid-oss/meteroid-go/commit/c010e490a29ec573cda54f63c474a7d5a43d508a))
* **api:** `GET /api/v1/features/{id_or_code}`: the response property `feature_type` became optional for the status `200` ([c010e49](https://github.com/meteroid-oss/meteroid-go/commit/c010e490a29ec573cda54f63c474a7d5a43d508a))
* **api:** `GET /api/v1/features`: added `#/components/schemas/FeatureType, subschema [#2](https://github.com/meteroid-oss/meteroid-go/issues/2)` to the `data/items/feature_type` response property `oneOf` list for the response status `200` ([c010e49](https://github.com/meteroid-oss/meteroid-go/commit/c010e490a29ec573cda54f63c474a7d5a43d508a))
* **api:** `GET /api/v1/features`: added `#/components/schemas/ResetPeriod, subschema [#2](https://github.com/meteroid-oss/meteroid-go/issues/2)` to the `data/items/entitlement/oneOf[#/components/schemas/Entitlement]/value/oneOf[#/components/schemas/MeteredEntitlementValue]/reset_period` response property `oneOf` list for the response status `200` ([c010e49](https://github.com/meteroid-oss/meteroid-go/commit/c010e490a29ec573cda54f63c474a7d5a43d508a))
* **api:** `GET /api/v1/features`: the response property `data/items/feature_type` became optional for the status `200` ([c010e49](https://github.com/meteroid-oss/meteroid-go/commit/c010e490a29ec573cda54f63c474a7d5a43d508a))
* **api:** 54 more breaking changes ([c010e49](https://github.com/meteroid-oss/meteroid-go/commit/c010e490a29ec573cda54f63c474a7d5a43d508a))
* **api:** update `DELETE /api/v1/connected-accounts/{id}` and 6967 more ([c010e49](https://github.com/meteroid-oss/meteroid-go/commit/c010e490a29ec573cda54f63c474a7d5a43d508a))
* **api:** update SDKs to meteroid 0.1.0 ([#34](https://github.com/meteroid-oss/meteroid-go/issues/34)) ([c010e49](https://github.com/meteroid-oss/meteroid-go/commit/c010e490a29ec573cda54f63c474a7d5a43d508a))

## [0.31.8](https://github.com/meteroid-oss/meteroid-go/compare/v0.31.7...v0.31.8) (2026-11-25)


### Features

* **api:** update `GET /api/v1/licenses`, `GET /api/v1/licenses/{license_id}`, `POST /api/v1/licenses`, `POST /api/v1/licenses/{license_id}/revoke` ([dd3c725](https://github.com/meteroid-oss/meteroid-go/commit/dd3c7253c1e3da6c8fdb00ac43d9f3a8a52f30bb))
* **api:** update SDKs to meteroid 0.1.0 ([#31](https://github.com/meteroid-oss/meteroid-go/issues/31)) ([dd3c725](https://github.com/meteroid-oss/meteroid-go/commit/dd3c7253c1e3da6c8fdb00ac43d9f3a8a52f30bb))

## [0.31.7](https://github.com/meteroid-oss/meteroid-go/compare/v0.31.6...v0.31.7) (2026-11-23)


### Features

* **api:** add `POST /api/v1/events/{event_id}/amend`, `POST /api/v1/events/{event_id}/void` ([d8f8cc9](https://github.com/meteroid-oss/meteroid-go/commit/d8f8cc970ef8a76c899234b75ed4869ed02dc536))
* **api:** update `GET /api/v1/invoices`, `GET /api/v1/invoices/{invoice_id}`, `PATCH /api/v1/invoices/{invoice_id}/custom-properties`, `POST /api/v1/invoices/{invoice_id}/refresh` ([d8f8cc9](https://github.com/meteroid-oss/meteroid-go/commit/d8f8cc970ef8a76c899234b75ed4869ed02dc536))
* **api:** update SDKs to meteroid 0.1.0 ([#29](https://github.com/meteroid-oss/meteroid-go/issues/29)) ([d8f8cc9](https://github.com/meteroid-oss/meteroid-go/commit/d8f8cc970ef8a76c899234b75ed4869ed02dc536))

## [0.31.6](https://github.com/meteroid-oss/meteroid-go/compare/v0.31.5...v0.31.6) (2026-11-22)


### Features

* **api:** update `GET /api/v1/subscriptions/{subscription_id}`, `PATCH /api/v1/subscriptions/{subscription_id}`, `POST /api/v1/subscriptions`, `POST /api/v1/subscriptions/{subscription_id}/cancel` ([ca56303](https://github.com/meteroid-oss/meteroid-go/commit/ca56303077bf3dfb7f8f99e1083fe6d6eadbcb76))
* **api:** update SDKs to meteroid 0.1.0 ([#27](https://github.com/meteroid-oss/meteroid-go/issues/27)) ([ca56303](https://github.com/meteroid-oss/meteroid-go/commit/ca56303077bf3dfb7f8f99e1083fe6d6eadbcb76))

## [0.31.5](https://github.com/meteroid-oss/meteroid-go/compare/v0.31.4...v0.31.5) (2026-11-22)


### Features

* **api:** add `POST /api/v1/invoices/{invoice_id}/mark-paid`, `POST /api/v1/invoices/{invoice_id}/mark-uncollectible`, `POST /api/v1/invoices/{invoice_id}/payments`, `POST /api/v1/invoices/{invoice_id}/payments/{transaction_id}/reverse` ([051468c](https://github.com/meteroid-oss/meteroid-go/commit/051468ce35a442d8bf9acfe29c970e00192d6959))
* **api:** update `GET /api/v1/credit-notes`, `GET /api/v1/credit-notes/{credit_note_id}`, `GET /api/v1/invoices`, `GET /api/v1/invoices/{invoice_id}`, `GET /api/v1/metrics/{metric_id}` and 11 more ([051468c](https://github.com/meteroid-oss/meteroid-go/commit/051468ce35a442d8bf9acfe29c970e00192d6959))
* **api:** update SDKs to meteroid 0.1.0 ([#25](https://github.com/meteroid-oss/meteroid-go/issues/25)) ([051468c](https://github.com/meteroid-oss/meteroid-go/commit/051468ce35a442d8bf9acfe29c970e00192d6959))

## [0.31.4](https://github.com/meteroid-oss/meteroid-go/compare/v0.31.3...v0.31.4) (2026-11-13)


### Features

* **api:** update `GET /api/v1/licenses`, `GET /api/v1/licenses/{license_id}`, `POST /api/v1/licenses`, `POST /api/v1/licenses/{license_id}/revoke` ([bbe779d](https://github.com/meteroid-oss/meteroid-go/commit/bbe779d754c7d708f705d33e7f862b2a2e7cc91e))
* **api:** update SDKs to meteroid 0.1.0 ([#23](https://github.com/meteroid-oss/meteroid-go/issues/23)) ([bbe779d](https://github.com/meteroid-oss/meteroid-go/commit/bbe779d754c7d708f705d33e7f862b2a2e7cc91e))

## [0.31.3](https://github.com/meteroid-oss/meteroid-go/compare/v0.31.2...v0.31.3) (2026-11-06)


### Features

* **api:** update `GET /api/v1/usage/customer/{customer_id}/costs`, `GET /api/v1/usage/customer/{customer_id}/events`, `GET /api/v1/usage/subscription/{subscription_id}/costs`, `GET /api/v1/usage/subscription/{subscription_id}/events`, `POST webhook:payment.failed` and 5 more ([1a260a1](https://github.com/meteroid-oss/meteroid-go/commit/1a260a18558e7ca24054cfc91b7f411c8bdc6069))
* **api:** update SDKs to meteroid 0.1.0 ([#21](https://github.com/meteroid-oss/meteroid-go/issues/21)) ([1a260a1](https://github.com/meteroid-oss/meteroid-go/commit/1a260a18558e7ca24054cfc91b7f411c8bdc6069))

## [0.31.2](https://github.com/meteroid-oss/meteroid-go/compare/v0.31.1...v0.31.2) (2026-11-05)


### Features

* **api:** update `PATCH /api/v1/customers/{id_or_alias}/budgets/{budget_id}`, `PATCH /api/v1/customers/{id_or_alias}/wallets/{currency}`, `POST /api/v1/customers/{id_or_alias}/budgets`, `PUT /api/v1/plans/versions/{plan_version_id}/minimum`, `PUT /api/v1/plans/{plan_id}` ([94219c6](https://github.com/meteroid-oss/meteroid-go/commit/94219c6dfa6903112b333937742236c9a39a0198))
* **api:** update SDKs to meteroid 0.1.0 ([#19](https://github.com/meteroid-oss/meteroid-go/issues/19)) ([94219c6](https://github.com/meteroid-oss/meteroid-go/commit/94219c6dfa6903112b333937742236c9a39a0198))

## [0.31.1](https://github.com/meteroid-oss/meteroid-go/compare/v0.31.0...v0.31.1) (2026-10-30)


### Features

* **api:** add `GET /api/v1/licenses`, `GET /api/v1/licenses/{license_id}`, `GET /api/v1/licenses/{license_id}/activation-code`, `GET /api/v1/licensing/signing-keys`, `POST /api/v1/licenses` and 2 more ([ccfcc8a](https://github.com/meteroid-oss/meteroid-go/commit/ccfcc8aeb4672273c0489a890533d1dee9f39951))
* **api:** update `GET /api/v1/plans`, `GET /api/v1/plans/{plan_id}`, `PATCH /api/v1/plans/{plan_id}`, `POST /api/v1/custom-property-definitions`, `POST /api/v1/plans` and 3 more ([ccfcc8a](https://github.com/meteroid-oss/meteroid-go/commit/ccfcc8aeb4672273c0489a890533d1dee9f39951))
* **api:** update SDKs to meteroid 0.1.0 ([#17](https://github.com/meteroid-oss/meteroid-go/issues/17)) ([ccfcc8a](https://github.com/meteroid-oss/meteroid-go/commit/ccfcc8aeb4672273c0489a890533d1dee9f39951))

## [0.31.0](https://github.com/meteroid-oss/meteroid-go/compare/v0.30.1...v0.31.0) (2026-10-28)


### ⚠ BREAKING CHANGES

* **api:** update SDKs to meteroid 0.1.0 ([#15](https://github.com/meteroid-oss/meteroid-go/issues/15))
* **api:** `GET /api/v1/coupons`: added `#/components/schemas/CreditDiscount` to the `data/items/discount` response property `oneOf` list for the response status `200`
* **api:** `GET /api/v1/coupons/{coupon_id}`: added `#/components/schemas/CreditDiscount` to the `discount` response property `oneOf` list for the response status `200`
* **api:** `GET /api/v1/plans`: added `#/components/schemas/CreditPlanFee` to the `data/items/price_components/items/fee/oneOf[#/components/schemas/Fee]/` response property `oneOf` list for the response status `200`
* **api:** `GET /api/v1/plans/{plan_id}`: added `#/components/schemas/CreditPlanFee` to the `price_components/items/fee/oneOf[#/components/schemas/Fee]/` response property `oneOf` list for the response status `200`
* **api:** `GET /api/v1/products`: added `#/components/schemas/CreditFeeStructure` to the `data/items/fee_structure` response property `oneOf` list for the response status `200`
* **api:** `GET /api/v1/products/{product_id}`: added `#/components/schemas/CreditFeeStructure` to the `fee_structure` response property `oneOf` list for the response status `200`
* **api:** `GET /api/v1/subscriptions/{subscription_id}`: added `#/components/schemas/CreditDiscount` to the `applied_coupons/items/coupon/discount` response property `oneOf` list for the response status `200`
* **api:** `GET /api/v1/subscriptions/{subscription_id}`: added `#/components/schemas/CreditFee` to the `add_ons/items/fee` response property `oneOf` list for the response status `200`
* **api:** `GET /api/v1/subscriptions/{subscription_id}`: added `#/components/schemas/CreditFee` to the `components/items/fee` response property `oneOf` list for the response status `200`
* **api:** `PATCH /api/v1/coupons/{coupon_id}`: added the new required request property `discount/oneOf[#/components/schemas/CouponDiscount]/oneOf[#/components/schemas/FixedDiscount]/type`
* **api:** 90 more breaking changes

### Features

* **api:** `GET /api/v1/coupons/{coupon_id}`: added `#/components/schemas/CreditDiscount` to the `discount` response property `oneOf` list for the response status `200` ([eb2e9c6](https://github.com/meteroid-oss/meteroid-go/commit/eb2e9c6e2f72cb3e4b4220dc53ee695f9a19f905))
* **api:** `GET /api/v1/coupons`: added `#/components/schemas/CreditDiscount` to the `data/items/discount` response property `oneOf` list for the response status `200` ([eb2e9c6](https://github.com/meteroid-oss/meteroid-go/commit/eb2e9c6e2f72cb3e4b4220dc53ee695f9a19f905))
* **api:** `GET /api/v1/plans/{plan_id}`: added `#/components/schemas/CreditPlanFee` to the `price_components/items/fee/oneOf[#/components/schemas/Fee]/` response property `oneOf` list for the response status `200` ([eb2e9c6](https://github.com/meteroid-oss/meteroid-go/commit/eb2e9c6e2f72cb3e4b4220dc53ee695f9a19f905))
* **api:** `GET /api/v1/plans`: added `#/components/schemas/CreditPlanFee` to the `data/items/price_components/items/fee/oneOf[#/components/schemas/Fee]/` response property `oneOf` list for the response status `200` ([eb2e9c6](https://github.com/meteroid-oss/meteroid-go/commit/eb2e9c6e2f72cb3e4b4220dc53ee695f9a19f905))
* **api:** `GET /api/v1/products/{product_id}`: added `#/components/schemas/CreditFeeStructure` to the `fee_structure` response property `oneOf` list for the response status `200` ([eb2e9c6](https://github.com/meteroid-oss/meteroid-go/commit/eb2e9c6e2f72cb3e4b4220dc53ee695f9a19f905))
* **api:** `GET /api/v1/products`: added `#/components/schemas/CreditFeeStructure` to the `data/items/fee_structure` response property `oneOf` list for the response status `200` ([eb2e9c6](https://github.com/meteroid-oss/meteroid-go/commit/eb2e9c6e2f72cb3e4b4220dc53ee695f9a19f905))
* **api:** `GET /api/v1/subscriptions/{subscription_id}`: added `#/components/schemas/CreditDiscount` to the `applied_coupons/items/coupon/discount` response property `oneOf` list for the response status `200` ([eb2e9c6](https://github.com/meteroid-oss/meteroid-go/commit/eb2e9c6e2f72cb3e4b4220dc53ee695f9a19f905))
* **api:** `GET /api/v1/subscriptions/{subscription_id}`: added `#/components/schemas/CreditFee` to the `add_ons/items/fee` response property `oneOf` list for the response status `200` ([eb2e9c6](https://github.com/meteroid-oss/meteroid-go/commit/eb2e9c6e2f72cb3e4b4220dc53ee695f9a19f905))
* **api:** `GET /api/v1/subscriptions/{subscription_id}`: added `#/components/schemas/CreditFee` to the `components/items/fee` response property `oneOf` list for the response status `200` ([eb2e9c6](https://github.com/meteroid-oss/meteroid-go/commit/eb2e9c6e2f72cb3e4b4220dc53ee695f9a19f905))
* **api:** `PATCH /api/v1/coupons/{coupon_id}`: added the new required request property `discount/oneOf[#/components/schemas/CouponDiscount]/oneOf[#/components/schemas/FixedDiscount]/type` ([eb2e9c6](https://github.com/meteroid-oss/meteroid-go/commit/eb2e9c6e2f72cb3e4b4220dc53ee695f9a19f905))
* **api:** 90 more breaking changes ([eb2e9c6](https://github.com/meteroid-oss/meteroid-go/commit/eb2e9c6e2f72cb3e4b4220dc53ee695f9a19f905))
* **api:** update SDKs to meteroid 0.1.0 ([#15](https://github.com/meteroid-oss/meteroid-go/issues/15)) ([eb2e9c6](https://github.com/meteroid-oss/meteroid-go/commit/eb2e9c6e2f72cb3e4b4220dc53ee695f9a19f905))
* **api:** update the API definitions ([eb2e9c6](https://github.com/meteroid-oss/meteroid-go/commit/eb2e9c6e2f72cb3e4b4220dc53ee695f9a19f905))

## [0.30.1](https://github.com/meteroid-oss/meteroid-go/compare/v0.30.0...v0.30.1) (2026-10-16)


### Bug Fixes

* **api:** update SDKs to meteroid 0.1.0 ([#13](https://github.com/meteroid-oss/meteroid-go/issues/13)) ([46c89ca](https://github.com/meteroid-oss/meteroid-go/commit/46c89ca3d980d62ecf004f4aa63ae5d62406033e))

## [0.30.0](https://github.com/meteroid-oss/meteroid-go/compare/v0.29.0...v0.30.0) (2026-10-09)


### ⚠ BREAKING CHANGES

* **api:** update SDKs to meteroid 0.1.0 ([#11](https://github.com/meteroid-oss/meteroid-go/issues/11))
* **api:** `POST /api/v1/events/ingest`: the `events/items/timestamp` request property `type/format` changed from `string` to `string, null/date-time`

### Features

* **api:** `POST /api/v1/events/ingest`: the `events/items/timestamp` request property `type/format` changed from `string` to `string, null/date-time` ([31e6cf3](https://github.com/meteroid-oss/meteroid-go/commit/31e6cf340264681c09071671fd2c2ffc8a3f09c7))
* **api:** add `DELETE /api/v1/webhooks/endpoints/{endpoint_id}` ([31e6cf3](https://github.com/meteroid-oss/meteroid-go/commit/31e6cf340264681c09071671fd2c2ffc8a3f09c7))
* **api:** update `GET /api/v1/plans` and 1029 more ([31e6cf3](https://github.com/meteroid-oss/meteroid-go/commit/31e6cf340264681c09071671fd2c2ffc8a3f09c7))
* **api:** update SDKs to meteroid 0.1.0 ([#11](https://github.com/meteroid-oss/meteroid-go/issues/11)) ([31e6cf3](https://github.com/meteroid-oss/meteroid-go/commit/31e6cf340264681c09071671fd2c2ffc8a3f09c7))

## [0.29.0](https://github.com/meteroid-oss/meteroid-go/compare/v0.28.0...v0.29.0) (2026-10-08)


### ⚠ BREAKING CHANGES

* **api:** update SDKs to meteroid 0.1.0 ([#9](https://github.com/meteroid-oss/meteroid-go/issues/9))

### Features

* **api:** update SDKs to meteroid 0.1.0 ([#9](https://github.com/meteroid-oss/meteroid-go/issues/9)) ([71ee10a](https://github.com/meteroid-oss/meteroid-go/commit/71ee10a371f75c0053f43ac388b5881bad2755b2))

## [0.28.0](https://github.com/meteroid-oss/meteroid-go/compare/v0.27.1...v0.28.0) (2026-10-07)


### ⚠ BREAKING CHANGES

* **api:** update SDKs to meteroid 0.1.0 ([#7](https://github.com/meteroid-oss/meteroid-go/issues/7))

### Features

* **api:** update SDKs to meteroid 0.1.0 ([#7](https://github.com/meteroid-oss/meteroid-go/issues/7)) ([be84478](https://github.com/meteroid-oss/meteroid-go/commit/be844783236237808864364cb901a10bcf6d6ab7))

## [0.27.1](https://github.com/meteroid-oss/meteroid-go/compare/v0.27.0...v0.27.1) (2026-10-06)


### Bug Fixes

* **api:** update SDKs to meteroid 0.1.0 ([#3](https://github.com/meteroid-oss/meteroid-go/issues/3)) ([2b85746](https://github.com/meteroid-oss/meteroid-go/commit/2b8574641617caad379ae4c79b9cc3e9f24c6953))

## [0.27.0](https://github.com/meteroid-oss/meteroid-go/compare/v0.1.0...v0.27.0) (2026-10-06)


### Features

* **api:** update SDKs to meteroid 0.1.0 ([#1](https://github.com/meteroid-oss/meteroid-go/issues/1)) ([8513e6e](https://github.com/meteroid-oss/meteroid-go/commit/8513e6e43f931bad05fe55cbdef812b83c9535ad))
