Transiter 0.5 will introduce support for the important parts of GTFS Static and all of GTFS Realtime.

This page describes the process/subtasks need for this project.

# GTFS Static

## Add scheduled service exceptions and frequencies

* Add a new table to store the contents of `calendar_dates.txt` and `frequencies.txt`.

* Will need to create dummy entries in `scheduled_service` for services that don't appear in `calendar.txt`.

* Will need to update service map trip filtering for "weekend", etc.

* Smoke test using LIRR, which currently doesn't work because of this.

## Enrich existing tables: `stop`, `route`, `trip`, `trip_stop_time`

* Add columns to these tables that are present in the static spec but missing from the DB.

## Add fare data

* The SF BART uses this, so will be a good example to smoke test on.

* Will need a `zone` table, as well as tables to store the fares.

* Endpoint: `systems/<system_id>/fares?origin_zone_id=L08&destination_zone_id=L03&route_id=L`?