# Change Log

All notable changes will be documented in this file.

## Head

### Added

* Support batch orders (#668)

### Changed

* Renamed `ConnectionStatus.AUTHENTICATING` (from `LOGIN_SENT`)

### Added

* Adding `Error.REDUCE_ONLY_WOULD_INCREASE`
* Adding `OrderAck.external_trace_id` and `OrderUpdate.external_trace_id` (#665)
* Adding `StreamStatus.peer` (#664)

## 1.2.0 &ndash; 2026-11-14

### Changed

* `ReferenceData.external_security_id` must be int64 (#660)

## 1.1.9 &ndash; 2026-10-18

### Added

* Adding `Trade.trade_conditions` and `Trade.trade_type` (#649)
* Adding `CreateOrder.execution_destination` and `OrderUpdate.execution_destination` (#637)
* Adding `ReferenceData.market_segment` and `MarketSegmentStatus` (#636)

## 1.1.8 &ndash; 2026-09-04

## 1.1.7 &ndash; 2026-08-08

### Changed

* Pre-compute the gateway's `external_order_id` (aka `ClOrdID`) (#617)

## 1.1.6 &ndash; 2026-07-08

## 1.1.5 &ndash; 2026-06-06

### Added

* Adding `RateLimitTrigger.request_limit` (#589)

## 1.1.4 &ndash; 2026-04-20

### Added

* Add new `RateLimitType` triggers (#579)

## 1.1.3 &ndash; 2026-03-12

### Changed

* Add `FundsUpdate.unrealized_pnl` (#571)

## 1.1.2 &ndash; 2026-02-08

## 1.1.1 &ndash; 2025-12-14

## 1.1.0 &ndash; 2025-11-22

### Changed

* Support leverage (CreateOrder, OrderAck, OrderUpdate) (#529)

## 1.0.9 &ndash; 2025-09-26

## 1.0.8 &ndash; 2025-08-16

### Changed

* Auto-generate time-series from history of event-logs and live data (#515)
* Better support for estimating P&L and funds (#514)

## 1.0.7 &ndash; 2025-07-02

### Changed

* Extend FundsUpdate with borrowed amount (#502)

## 1.0.6 &ndash; 2025-05-16

## 1.0.5 &ndash; 2025-03-26

### Added

* Control enabled/disabled state (#484)
* Support MassQuote (#483)

## 1.0.4 &ndash; 2024-12-30

## 1.0.3 &ndash; 2024-11-26

### Changed

* Add quantity type to order management (#469)
* Add settlement currency to reference data (#468)

## 1.0.2 &ndash; 2024-07-14

## 1.0.1 &ndash; 2024-04-14
