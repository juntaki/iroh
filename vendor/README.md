# Vendored noq / noq-proto 1.4.0, with one local change

`noq` and `noq-proto` are the crates.io 1.4.0 sources (MIT OR Apache-2.0, licence files kept).
Changes:

1. `noq-proto`: `PathEvent::Unresponsive { id }` is emitted once per streak, when a path's
   consecutive probe-timeout count reaches `PATH_UNRESPONSIVE_PTO_COUNT` (3). The count restarts
   at the next acknowledgement. Nothing is closed by the event.
2. `noq`: forwards that event on `Connection::path_events()`.

## Why

iroh keeps one IP path per connection and selects it by RTT. A path that blackholes keeps its last
good RTT and stays selected until the path idle timeout (15 s). `iroh`'s per-peer actor now
handles `Unresponsive` for the selected path: it excludes that connection's path from selection,
opens the best few (at most 4: validated first, then application-added, then lookup-only) other
known addresses, and selects again at once (a relay or another connection's path needs no new
`Established` event); the first new path that validates is selected too (the old one is closed as
redundant). The exclusion ends on `Responsive`, when the path is abandoned or the connection
closes; after a lagged event stream it is derived again from `pto_count`. In a network namespace with one path dropped by the kernel the same connection
answered again after 0.3-1.0 s instead of 15 s.
