<!-- Projekt.md - Ofelia - START -->
# Docker Stack: Ofelia (zentrale CronJobs)

Ofelia ist ein moderner Job-Scheduler fuer Docker (Cron-Ersatz). Er liest Job-Definitionen
aus Docker-Labels und fuehrt sie zeitgesteuert aus – entweder in bestehenden Containern
(`job-exec`) oder in kurzlebigen eigenen Containern (`job-run`).

Dieser Stack laeuft als Daemon (`--docker`) und bringt von Haus aus nur einen Cleanup-Job
fuer die eigenen Log-Reports mit. Weitere Jobs werden per Label hinzugefuegt (siehe README).

## Projektseite auf GitHub und Doku
<https://github.com/mcuadros/ofelia>

## Job-Dokumentation
<https://github.com/mcuadros/ofelia/blob/master/docs/jobs.md>
<!-- Projekt.md - Ofelia - ENDE -->
