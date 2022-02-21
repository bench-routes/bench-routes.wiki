This document aims to cover the ideas that are participating in Google Summer of Code 2021.

**Please note:**
* We strongly recommended contributing to Bench-Routes in code, before submitting a proposal.
* We are happy to accept ideas other than the ones listed below, however, please consider discussing either in the community chat or with the mentors and see if they are in the interests of mentoring it.

# Ideas

## Revamping the UI

**Mentors:** Muskan Khedia, Aquib Baig

**Required skills:** React

**Explanation:** The current UI of Bench-Routes is implemented using material-UI in react. This is great but seeing the needs of the project, it would be a lot better to re-implement with a user interface that occupies lesser space and is more compact to look at. Also, the current implementation is unmaintainable due to the complex code design. The newer implementation should be designed in a way that it is easier to maintain and modular to expand with additional components. Students are welcome to use their libraries in which they are comfortable.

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