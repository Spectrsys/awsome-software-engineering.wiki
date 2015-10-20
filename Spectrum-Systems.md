# About

SpectrumSystems employs a number of engineers on different continents.

We employ some very experienced, internationally recognized experts in Open Standards and Open Source Software. (Hadrian is one of the authors of the WS-BPEL 2.0 specification, an expert in integration and cloud computing, public speaker and a Vice President at the Apache Software Foundation; TODO: add a few more).

Spectrum System uses development techniques and processes proven very effective in delivering results quickly especially in a distributed environment. Distributed environments refer to both using systems scattered across the globe in private and public clouds (data centers) but also developers who live in different time zones yet need to communicate efficiently.

![Continuous Integration](https://github.com/azbarcea/awsome-software-engineering/blob/master/files/spectrum-systems-CI.png)

Such techniques were pioneered and perfected in the open source space where some of our employees were very active over more than a decade. The open source space is by its nature highly diverse and distributed.

Our key principles are:

* shorten feedback loops at all stages
* address the problem end-to-end, starting with the execution in production and working back towards developing the necessary pieces
* encourage reuse
* use commodity technologies whenever practical
* avoid vendor lock-in
* complete visibility at all stages


1. The quality of a system is directly proportional with the quality of testing. We insist on extensive testing of the services with develop. Unit and integration tests are an integral part of our deliverables.

2. Failures and surprises are largely reduced in production if testing is performed in environments that closely match the production environment. For that reason we rely on containerization techniques and microservices architectural style for integration testing in environments from development all the way to production. This ensures high consistency in our results. We strive to automate QA as well, whose job is mostly to ensure adequate test coverage and test quality instead of manually executing tests in a different environment.

3. In addition to testing we use static analysis tools (like checkstyle and sonar) to identify potential defects in our code.

4. We complement testing and static analysis with active monitoring of our services, to provide robust, highly-available solutions. We recognize that software development is a complex activity and bugs and inefficiencies are not always easy to spot and eliminate. It is however possible to achieve extremely robust solutions by introducing enough redundancy in the architecture, doubled by monitoring services capable to detect and isolate anomalies.