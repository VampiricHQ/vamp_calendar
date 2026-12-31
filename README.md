# vamp_calendar

Export UTC bookings, tickets and member feeds from a Blood 0.0.24 application. This package needs no effects or dependencies.

## Install

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. Your app supplies the events and decides who can download each feed.

Run from a generated Vampiric app with Blood 0.0.24.

```sh
blood pkg add github:VampiricHQ/vamp_calendar@v0.0.1
vamp check
vamp test
```

For a vendored alternative, copy `calendar.blood` and `package.blood` into `vendor/vamp_calendar/`, add `"vendor/vamp_calendar"` to the app's `workspace.blood` members and `Dep { name: "vamp_calendar", caps: [] }` to its `package.blood` dependencies. Run `blood pkg lock`, `blood check` and `blood test`. Run `blood check && blood lint && blood test` here to verify the package.

## A booking download

In `app/models/booking.blood`, load the booking through the authorized organization and member. Preserve the original globally unique UID across a reschedule or cancellation. Supply the record's last revision as `timestamp` and advance `sequence` when it changes. A cancellation uses the same UID with `.Cancelled`. The output marks the event transparent and omits the location and URL.

```blood
let event = vamp_calendar.Event {
    uid: "42@calendar.example",
    timestamp: std.time.parse_rfc3339("2026-10-30T18:20:28Z")?,
    starts_at: std.time.parse_rfc3339("2026-11-01T01:30:00-04:00")?,
    ends_at: std.time.parse_rfc3339("2026-11-01T01:30:00-05:00")?,
    summary: "Consultation",
    sequence: 2,
    status: .Confirmed,
    url: "https://calendar.example/bookings/42",
}
```

In `app/controllers/bookings.blood`, pass the authorized events to the renderer. One document can mix `.Tentative`, `.Confirmed` and `.Cancelled` events. Limit the scope and size before export. The entire document is held in memory.

```blood
priv fn calendar_download(events: [vamp_calendar.Event]) -> http.Response {
    if events.is_empty() { return http.Response.status(204) }
    let body = vamp_calendar.export_calendar(events, name: "My bookings", time_zone: "America/Toronto")
        ?? return http.Response.status(500)
    http.Response.text(200, move body)
        .with_header("Content-Type", "text/calendar; charset=utf-8")
        .with_header("Content-Disposition", "attachment; filename=bookings.ics")
        .with_header("Cache-Control", "private, no-store")
}
```

Use an application-generated HTTPS URL without credentials. Keep private management URLs out of shared feeds. Duplicate or blank UIDs, a negative sequence, invalid controls, empty feeds and ranges that end before or at the start on the wire fail with `CalendarError`.

## Wire format

The exporter emits [RFC 5545 UTC date-times](https://www.rfc-editor.org/rfc/rfc5545.html#section-3.3.5) at second precision. The two repeated local times above become distinct UTC instants. Optional `X-WR-CALNAME` and `X-WR-TIMEZONE` are display hints. [Text escaping](https://www.rfc-editor.org/rfc/rfc5545.html#section-3.3.11) and [line folding](https://www.rfc-editor.org/rfc/rfc5545.html#section-3.1) preserve UTF-8 and use CRLF. The scope is one-off event exports. Named-zone definitions, recurrence, alarms, invitation delivery and import remain outside this package.
