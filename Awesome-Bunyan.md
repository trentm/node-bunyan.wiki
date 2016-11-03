A (not so-)curated list of Bunyan-related software.


Inspired by [awesome-php](https://github.com/ziadoz/awesome-php).
Please feel free to add links!
Note that if this ends up not being well maintained, then [an npm bunyan
search](https://www.npmjs.com/search?q=bunyan) might work better for you.


# Table of Contents

- [Streams](#streams)
- [Frameworks](#frameworks)
- [Other Languages](#other-languages)

* * *

## Streams

- syslog: [node-bunyan-syslog](https://github.com/mcavage/node-bunyan-syslog) - Directing bunyan logging to a syslog server.
- slack [bunyan-slack](https://github.com/qualitybath/bunyan-slack) - Bunyan stream for Slack chat integration.
- fogbugz: [bunyan-fogbugz](https://github.com/qualitybath/bunyan-fogbugz) - Bunyan stream for sending automated crash reports to FogBugz
- cloudwatch: [bunyan-cloudwatch](https://github.com/mirkokiefer/bunyan-cloudwatch) - Bunyan stream for sending logs to AWS CloudWatch.
- winston: [node-bunyan-winston](https://github.com/trentm/node-bunyan-winston) - A demo showing how to use a winston logger with a bunyan-using library. Also a [comparison of Winston and Bunyan](http://strongloop.com/strongblog/compare-node-js-logging-winston-bunyan/).
- RequestCaptureStream: TODO: point to the `RequestCaptureStream` example from restify.
- gelf: [gelf-stream](https://github.com/mhart/gelf-stream) - Bunyan + Graylog2
- logentries: [logentries-stream](https://www.npmjs.org/package/logentries-stream) - Bunyan integration for <https://logentries.com>
- kafka: [bunyan-kafka](https://github.com/yunong/bunyan-kafka) - Bunyan integration for Kafka

## Frameworks

- [express-bunyan-logger](https://github.com/villadora/express-bunyan-logger) - Bunyan middleware for Express

## Other Languages

- [slog-bunyan](https://crates.io/crates/slog-bunyan) - Rust slog bunyan formatter.
- [bash-bunyan](https://github.com/trevoro/bash-bunyan) - A simple bunyan for Bash.
