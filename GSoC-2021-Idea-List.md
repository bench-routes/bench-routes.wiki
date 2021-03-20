This document aims to cover the ideas that are participating in Google Summer of Code 2021.

**Please note:**
* We strongly recommended contributing to Bench-Routes in code, before submitting a proposal.
* We are happy to accept ideas other than the ones listed below, however, please consider discussing either in the community chat or with the mentors and see if they are in the interests of mentoring it.

# Ideas


## Implement alerting based on the conditions/thresholds in Bench-routes.

**Mentors:** Muskan Khedia, Aquib Baig, Harkishen Singh

**Required skills:** Golang

**Explanation:** Bench-Routes is a monitoring tool that monitors various performance-based metrics of the mentioned API endpoints. Often, these metrics tend to cross a threshold after which, it becomes necessary for the user to be alerted. Think of a scenario when the memory used by your web-application is above 95%. If such a situation exists for a longer duration, it may end up with unintended results. To avoid such cases, alerting the concerned users is necessary so that they can take necessary measures at the right time.

Bench-Routes would natively support an alerting mechanism, where when a particular property (say request-response-duration) exceeds a threshold value, it will send a single user with some predefined message. The threshold values would be accepted via the configuration file and the alerts should be configurable via the UI.

For the initial implementation, alerting via sending mails should be supported at least.

## Revamping the UI

**Mentors:** Muskan Khedia, Aquib Baig

**Required skills:** React

**Explanation:** The current UI of Bench-Routes is implemented using material-UI in react. This is great but seeing the needs of the project, it would be a lot better to re-implement with a user-interface that occupies lesser space and is more compact to look at. Also, the current implementation is unmaintainable due to the complex code design. The newer implementation should be designed in a way that it is easier to maintain and modular to expand with additional components. Students are welcomed to use their libraries in which they are comfortable.

## Design of Scheduler for scheduling jobs and go-routines

**Mentors:** Muskan Khedia, Aquib Baig, Harkishen Singh

**Required skills:** Golang, Job scheduling algorithms

**Explanation:** Bench-Routes is designed to monitor a large set of application endpoints. This is done by launching multiple (in thousands) go-routines by the workers in a way that enables Bench-Routes to scale up towards handling a larger load. Though this method is good, we will like to have more control over the respective go-routines.

At present, routines launched by the workers are in no systematic order. There should be a proper and controlled way in which monitoring/scraping routines must be launched and terminated to ensure efficient resource utilization. Advanced developments can also be made in terms of visualizing the currently running routines and their state that helps the user understand how Bench-Routes is helpful to them. This will also help them configure Bench-Routes effectively, enabling them to extract the best out of it.

For reference, see https://github.com/bamzi/jobrunner.

##  Collector integration with dashboard

**Mentors:** Muskan Khedia, Aquib Baig

**Required skills:** Golang, React

**Explanation:** Bench-Routes takes the help of collectors to get more/detailed insights into a system. Currently, the implemented collectors are process collector (helps monitor a process), journal collector (helps monitor events by systemd) and system collector (monitoring system-level information like CPU, memory, disk, etc). Some of these collectors are always enabled and the remaining are not enabled, depending upon their particular use-case. 

This idea aims to implement collectors as a pluggable option so that users can enable or disable them, right from the user-interface. This will help them ease the work and offer a better user experience.

## Bench-CLI

**Mentors:** Harkishen Singh

**Required skills**: Golang

**Explanation**: This idea aims to develop a command-line interface for Bench-Routes. This will be handy for a host of reasons. Some of them include:
1. Scraped information of monitored targets in Bench-Routes are saved as time-series. These are shown in graphs at present. The tool will help query values via CLI and show results in tabular form for various queries. This will help with viewing data in better granularity.
2. Get the list of `DOWN` or `UP` targets.
3. Bulk import of targets using Postman's export file.
4. Create tsdb dumps in `CSV`, `JSON`, `YAML` files

Feel free to propose more feature that you think is helpful to the project.

## Make Bench-Routes run on Windows

**Mentors:**

**Required skills:** Golang

**Explanation:** Bench-Routes currently runs well on Linux and Mac distributions. But the same is not true. It will be nice for the project to support running on a Windows environment. This will require thorough research of unsupported parts in Windows done by Bench-Routes and re-writing those components to run on Windows natively.

## Make current metrics work on more OS platforms

**Mentors:** Harkishen-Singh

**Required skills:** Golang

**Explanation:** Bench-Routes uses custom metrics to get information on the host system. This works well for Linux only. Metrics should be made supported on other OS systems like Mac and Windows. A way to do this would be using a cross-compatible library than running shell commands in the shell. If some metric does not work on a system, then it should not block Bench-Routes, rather warn and move ahead.

## Mentors Contact Info:

* Muskan Khedia (muskan.khedia2000@gmail.com)
* Aquib Baig (aquibbaig97@gmail.com)
* Harkishen Singh (harkishensingh909@gmail.com)
