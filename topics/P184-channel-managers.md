# P184 · Channel managers

Approved 13 December 2026. See [[designs/P184-channel-managers]] and [[decisions/P121-channels]].

Noam's implementation is in [PR #41](https://github.com/AGilai/kehilot/pull/41) on `noam/p184-channel-managers`. The approved editor supports manager appointments, named recipient overrides, and a read-only channel history. Managers open their channels from אני. The server rechecks their tenant membership and eligibility, retains a management fallback for legacy or vacant channels, and protects directory-hidden identities. The main announcements channel stays with community management.

The audit starts when enabled for existing channels and records creation for new channels. P183 remains in Asaf's lane.

See the [client and server verification](https://github.com/AGilai/kehilot/actions/runs/49100173286), [browser verification and artifacts](https://github.com/AGilai/kehilot/actions/runs/49100607795), and [[handoffs/2026-12-13-p184-channel-managers]].
