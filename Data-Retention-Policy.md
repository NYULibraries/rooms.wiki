- __User Cleanup__
  Users who've been inactive for over a year are deleted at the beginning of the academic year along with their associated reservations.

- __Reservation Cleanup__
  For troubleshooting and reporting, the Room Reservation application flags and retains all deleted and past reservations. These records are purged permanently at the beginning of the academic year if they have an "end date" expired by a year.

## Scheduled Jobs
These cleanups are managed through scheduled jobs in Jenkins. Checkout our [[Scheduled Jobs]] wiki page for more information.