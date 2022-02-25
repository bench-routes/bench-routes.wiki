This document aims to cover the ideas that are participating in Google Summer of Code 2021.

**Please note:**
* We strongly recommended contributing to Bench-Routes in code, before submitting a proposal.
* We are happy to accept ideas other than the ones listed below, however, please consider discussing either in the community chat or with the mentors and see if they are in the interests of mentoring it.

# Ideas

## Update data fetching service using react query

**Project Type:** Medium-Sized (175 hours)

**Mentors:** Muskan Khedia, Aquib Baig

**Required skills:** React

**Explanation:** Currently, we have a reusable fetch service for data-fetching in the dashboard. Since we would deal with large lumps of data coming in from the bench routes server, it makes sense to cache responses in the browser. React query seems to be the best out there for handling such cases along with other customizations as well. This task also involves integrations testing once the service is in place.

## Dedicated insights to individual route entries
**Project Type:** Large-Sized (350 hours)

**Mentors:** Aquib Baig, Muskan Khedia

**Required skills:** React, Golang

**Explanation:** We have a very simple interface in the dashboard that lets users select a particular route in the left panel and view insights on the right. We'd want to take this to a new level by giving each route its own page. This page contains data tailored to this route along with insights. This task involves creating/editing API endpoints in the bench routes server and creating views on the dashboard.

## Implement the alerting service

**Project Type:** Large-Sized (350 hours)

**Mentors:** Muskan Khedia

**Required skills:** Golang

**Explanation:** Bench routes will keep monitoring your routes and you get insights in real time. We need a flexible alerting service which can update the user when certain actions are triggered. (For example: when ping to a certain route exceeds a certain value).

## Mentors Contact Info:

* Muskan Khedia (muskan.khedia2000@gmail.com)
* Aquib Baig (aquibbaig97@gmail.com)
* Harkishen Singh (harkishensingh909@gmail.com)