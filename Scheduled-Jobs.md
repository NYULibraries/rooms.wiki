There are some regularly scheduled jobs run for Rooms ran through Jenkins.

### Cache Reporting Facets [![Build Status](http://jenkins.library.nyu.edu/buildStatus/icon?job=Room Reservation Development Cache Reporting Cron)](http://jenkins.library.nyu.edu/view/Crons/job/Room%20Reservation%20Development%20Cache%20Reporting%20Cron/)

Delete the cache and recache fields for reporting controller. Runs every night @ midnight.

Because this caches every night there may not be up-to-date faceted information for generating reports.

### Cleanup [![Build Status](http://jenkins.library.nyu.edu/buildStatus/icon?job=Room Reservation Production Cleanup Cron)](http://jenkins.library.nyu.edu/view/Crons/job/Room%20Reservation%20Production%20Cleanup%20Cron/)

Permanently remove reservations that are over a year old and users who haven't accessed the system in over a year. This accounts for all the deleted reservations which are still stored for troubleshooting purposes. Runs every year on September 1st @ 4am
