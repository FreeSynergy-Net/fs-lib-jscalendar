# Open work – fs-lib-jscalendar

Open items for this repo. Done = tick the line in the same commit that does the work.

- [ ] 23.12. The typed RecurrenceRule is in the crate (`recurrence/rule.rs`); what is open is the recurrence column of the planning module, which waits for the JSCalendar conversion. The rename to fs-format-jscalendar and the move of Zone and Origin come with the interfaces 0.9.0 wave; changes before it go in under the old name and are carried by the rename.
- [ ] 21.12. Event location step v5: JSCalendar locations name · Adds the v5 step for event location with the name of the locations entry
- [ ] 21.12. Hints H1 to H3 for the next version: changelog examples in the calendar repo are archive only; README tag; RelativeTo documentation · Input for the next library release.
- [ ] 21.12. Name clash for progress channel · The channel name progress means a percentage in our tasks but a status in the JSCalendar standard; clarify the name. (decision needed)
- [ ] 21.12. Progress type placement: no `Progress` type exists in the crate yet (checked 24.12., only a mention in `upgrade.rs`); it belongs here, with the percentage-vs-status name decision of the card above
- [ ] 21.12. Non-Gregorian recurrence scale: the rule carries `rscale` and the writer emits RSCALE/SKIP (RFC 7529, checked 24.12.), but the reader still lists RSCALE as outside the subset (`recurrence/read.rs`): read it; needed for non-Gregorian birthdays and holidays in iCalendar export
- [ ] 24.12. Rename: the crate is still `fs-jscalendar` (checked in Cargo.toml). The old target name fs-lib-jscalendar is OBSOLETE: the format wave renames it to `fs-format-jscalendar` (one wave, every consumer moves, no alias); the first consumer is the event natives conversion.
- [ ] 21.12. Tag v0.1.0 deleted on origin · the origin tag v0.1.0 was deleted on 8 November, and its target commit is not in the feed, so the local commit cannot be proven (decision needed) (24.12.: the local tag v0.1.0 exists; compare it with the origin feed before deciding)
- [ ] 24.12. K1 (A3): raise the pin of check.yml, windows.yml and platform.yml from round 13b (988f0b42) to pin round 14 on the next touch of this repo.
