Transiter 0.5 will introduce support for the important parts of GTFS Static and all of GTFS Realtime.

This page describes the process/subtasks need for this project.

# GTFS Static

## New `agency` table

* Add a table replicating `agency.txt` in the static spec, and add column to the `route` table foreign keying into the new `agency` table. 

* Add supporting import code to populate the table and the foreign key.

* Add `systems/<system_id>/agencies` and `systems/<system_id>/agencies/<agency_id>` endpoints.

## Add scheduled service exceptions

* Add a new table to store the contents of `calendar_dates.txt`.

* Will need to create dummy entries in `scheduled_service` for services that don't appear in `calendar.txt`.

## Enrich existing tables: `stop`, `route`, `trip`, `trip_stop_time`

* Add columns to these tables that are present in the static spec but missing from the DB.




