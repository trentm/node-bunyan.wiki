A (not so-)curated list of Bunyan-related software.


Inspired by [awesome-php](https://github.com/ziadoz/awesome-php).
Please feel free to add links!
Note that if this ends up not being well maintained, then [an npm bunyan
search](https://www.npmjs.com/search?q=bunyan) might work better for you.


# Table of Contents

- [Streams](#streams)
- [Frameworks](#frameworks)
- [Other Languages](#other-languages)
- [Log collectors](#log-collectors)
- [Viewers](#viewers)

* * *

## Streams
- [bunyan-logrocket](https://www.npmjs.com/package/@audibene/bunyan-logrocket-stream) - Bunyan stream for sending logs to LogRocket.
- [bunyan-cloudwatch](https://github.com/mirkokiefer/bunyan-cloudwatch) - Bunyan stream for sending logs to AWS CloudWatch.
- [bunyan-nats](https://github.com/dioptre/bunyan-nats) - Bunyan for NATS.io
- [bunyan-dynamo](https://github.com/ssmereka/bunyan-dynamo) - Bunyan stream for sending logs to AWS [DynamoDB](https://aws.amazon.com/dynamodb/).
- [bunyan-fogbugz](https://github.com/qualitybath/bunyan-fogbugz) - Bunyan stream for sending automated crash reports to FogBugz
- [gelf-stream](https://github.com/mhart/gelf-stream) - Bunyan + Graylog2 (!!! has a bug that crashes when objects with circular references given https://github.com/mhart/gelf-stream/issues/15)
- [bunyan-kafka](https://github.com/yunong/bunyan-kafka) - Bunyan integration for Kafka
- [bunyan-transport](https://www.npmjs.com/package/bunyan-transport) - Light weight Bunyan transport stream for logentries (No dependency on any other module)
- [logentries-stream](https://www.npmjs.org/package/logentries-stream) - Bunyan integration for <https://logentries.com>
- TODO: point to the `RequestCaptureStream` example from restify.
- [bunyan-slack](https://github.com/qualitybath/bunyan-slack) - Bunyan stream for Slack chat integration.
- [node-bunyan-syslog](https://github.com/mcavage/node-bunyan-syslog) - Directing bunyan logging to a syslog server.
- [modern-syslog](https://github.com/strongloop/modern-syslog) - Uses libc syslog API, but is async. See [usage with bunyan example](https://github.com/trentm/node-bunyan/issues/453).
- [node-bunyan-winston](https://github.com/trentm/node-bunyan-winston) - A demo showing how to use a winston logger with a bunyan-using library. Also a [comparison of Winston and Bunyan](http://strongloop.com/strongblog/compare-node-js-logging-winston-bunyan/).
- [bunyan-newrelic-stream](https://github.com/pwmckenna/bunyan-newrelic-stream) - Bunyan integration with NewRelic that reports anything logged at log level `error`.
- [bunyan-elasticsearch-bulk](https://github.com/Milad/bunyan-elasticsearch-bulk) - Sends logs to an Elastic Search server in bulk, to save resources.
- [bunyan-seq](https://github.com/datalust/bunyan-seq) - Bunyan stream for Seq event logs
- [bunyan-logstash-tcp](https://github.com/transcovo/bunyan-logstash-tcp) - Logstash TCP stream for Bunyan
- [bunyan-teams](https://www.npmjs.com/package/bunyan-teams) - Teams incoming weebhook for Bunyan
- [bunyan-chat](https://github.com/CarlosLecval/bunyan-chat) - Bunyan stream for Slack and Discord webhooks
- [datadog-logger-integrations](https://github.com/marklai1998/datadog-logger-integrations) - Bunyan stream for [Datadog](https://www.datadoghq.com/)

## Frameworks

- [express-bunyan-logger](https://github.com/villadora/express-bunyan-logger) - Bunyan middleware for Express
- [browser-bunyan](https://github.com/philmander/browser-bunyan) - An adaptation of Bunyan specifically for the browser.

## Monkey Patches
- [@northscaler/bunyaner](https://www.npmjs.com/package/@northscaler/bunyaner) - Enhancements to bunyan: log methods return values for inline logging & support deferred logging

## Other Languages

- [slog-bunyan](https://crates.io/crates/slog-bunyan) - Rust slog bunyan formatter.
- [bash-bunyan](https://github.com/trevoro/bash-bunyan) - A simple bunyan for Bash.
- [Ougai](https://github.com/tilfin/ougai) - A Ruby logging library compatible with Bunyan.
- [log4j2-bunyan-layout](https://github.com/dekobon/log4j2-bunyan-layout) - A Java Log4j2 bunyan log output format.

## Log collectors
- [Fluentd](http://docs.fluentd.org) - the Ruby gem [fluent-plugin-jsonish](https://rubygems.org/gems/fluent-plugin-jsonish) contains a nodejs_bunyan input plugin

## Viewers
- [bunyan-view](https://github.com/dekobon/bunyan-view) - a rust port of the bunyan CLI command