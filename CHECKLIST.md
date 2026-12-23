# Open work – fs-lib-jscalendar

Open items for this repo. Done = tick the line in the same commit that does the work.

- [x] 21.12. Bug: upgrade drops the first array rule silently when both recurrenceRule and recurrenceRules are given · Put it into legacy with a note and add a test, together with calendar step 5d-2
- [x] 21.12. Bug: upgrade sets version also on group entries (the spec says MUST NOT; the group itself MUST) · Correct to 2.0 together with calendar step 5d-2
- [ ] 23.12. The typed RecurrenceRule is in the crate (`recurrence/rule.rs`); what is open is the recurrence column of the planning module, which waits for the JSCalendar conversion. The rename to fs-format-jscalendar and the move of Zone and Origin come with the interfaces 0.9.0 wave; changes before it go in under the old name and are carried by the rename.
- [ ] 21.12. Event location step v5: JSCalendar locations name · Adds the v5 step for event location with the name of the locations entry
- [ ] 21.12. Hints H1 to H3 for the next version: changelog examples in the calendar repo are archive only; README tag; RelativeTo documentation · Input for the next library release.
- [ ] 21.12. Library main is red because the check workflow still pins an old commit · Fix the pin, then the README branches of the library can land.
- [ ] 21.12. Name clash for progress channel · The channel name progress means a percentage in our tasks but a status in the JSCalendar standard; clarify the name. (decision needed)
- [ ] 21.12. Progress type placement · The Progress type belongs in fs-lib-jscalendar
- [ ] 21.12. Read and write non-Gregorian recurrence scale · the recurrence rule's scale field is not read yet; needed for non-Gregorian birthdays and holidays in iCalendar export
- [ ] 21.12. Rename fs-jscalendar to fs-lib-jscalendar · Library rename
- [ ] 21.12. Tag v0.1.0 deleted on origin · the origin tag v0.1.0 was deleted on 8 November, and its target commit is not in the feed, so the local commit cannot be proven (decision needed)
- [ ] 21.12. Windows workflow for fs-jscalendar · Only check.yml exists; add windows.yml as in fs-objects, since Windows matters for the first users and fs-module-event uses this library
