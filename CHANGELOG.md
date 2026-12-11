# CHANGELOG

## Unreleased

- drop support for Ruby 3.2 (now requires Ruby >= 3.3); test on Ruby 4.0 and develop on Ruby 4.0

## v2.3.1

- balanced mode now keeps calls `interval / size` apart after the queue has been idle; previously an idle interval let `size` calls through at once and the queue kept bursting until reset (#61)
- balanced ring is built from a single clock read (#62)

## v2.3.0

- add support for resetting RateQueue
- add support for resetting mixin-limited method

## v2.2.2

- security update to rake 13.0.6 [CVE-2020-8130]

## v2.2.0

- adds support for "balancing" requests over time

## v2.1.0

- add support to call a block when limiting takes place

## v2.0.1

- eliminate kwarg warning in ruby 2.7 (while still supporting 2.6)

## v2.0.0

- end support for ruby 2.3/2.4/2.5
- test on ruby 2.6/2.7/3.0 (using ruby 2.7 for development)

## v1.1.0

- using Process.clock_gettime(Process::CLOCK_MONOTONIC) instead of Time.now for improved accuracy

## v1.0.2

- DOCFIX: fix name of gem in README
- BUGFIX: add ruby-limiter.rb so that it works better with bundler

## v1.0.1

- BUGFIX: support arguments for throttled methods

## v1.0.0

- initial release
