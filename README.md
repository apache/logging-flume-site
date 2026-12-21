<!--
Licensed to the Apache Software Foundation (ASF) under one or more
contributor license agreements.  See the NOTICE file distributed with
this work for additional information regarding copyright ownership.
The ASF licenses this file to you under the Apache License, Version 2.0
(the "License"); you may not use this file except in compliance with
the License.  You may obtain a copy of the License at

     http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# Apache Flume website

This repository contains the archive of the Apache Flume 1.x website, in `src/site/static/1.x`.
Flume 1.x is no longer supported, so the archive only receives fixes.

The Flume 2.x websites are published directly from the repositories of Flume and its sub-projects, e.g. [`logging-flume`](https://github.com/apache/logging-flume).

## Building

The website is built with the same workflows as the [Logging Services website](https://github.com/apache/logging-site), but has no Antora content: Maven only copies the static files.

```shell
./mvnw site
```

The result is in `target/site`.

## Publishing

The `deploy-site` workflow stages the website of `main` to `logging-flume.staged.apache.org`.
Pushing to `main-site-pro` publishes it to `flume.apache.org`.
