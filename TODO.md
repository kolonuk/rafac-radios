# TODO

Findings from a code review of the codebase against the README. The repo was reviewed at commit `dd3432a`. `go test -race` passes, but the tests do not cover the issues below.

## 1. Blockers

- [ ] **Students join as tutors.** The server sets `isTutor := msg.StudentID == "" && msg.UserID != ""` (`main.go`, `join` case), but `static/app.js` never sends `student_id`. Every client that joins is treated as a tutor, so the student UI never finds itself in the student list. A scratch test replaying the exact join message from `app.js` produced `tutors=[student_x, tutor1] students=0`.
  - Send an explicit `role` in the join message.
  - Have `/tutor` issue a short-lived signed token after the system code check, and require it for tutor joins. Today anyone with a WebSocket can join a lesson as a tutor without the code, and can reactivate an ended lesson.
- [ ] **Panics leave the lesson locked.** Handlers take `l.mu.Lock()` without `defer`, so a panic deadlocks that lesson.
  - `assign_callsign` with verification on dereferences `Students[state.UserID].Name`, which is nil after `clean_students`.
  - `role_change` dereferences `s.Name` on a missing student.
  - Handle each message inside a function that uses `defer l.mu.Unlock()`, and add a `recover` around the read loop.
- [ ] **Student identity is lost on refresh or reconnect.** The student ID is random per page load (`app.js` `initStudent`) and the server ignores the `UserID` it generates. A dropped socket deletes the student, and `ws.onclose` reconnects after 2 seconds as a brand new student with no callsign or frequency.
  - Store the ID in `sessionStorage`.
  - Keep the student for about 60 seconds after disconnect and let a rejoin with the same ID restore state.
  - Show an "Offline" badge to tutors while the student is away.
- [ ] **Microphone capture needs HTTPS.** `getUserMedia` only works on localhost or HTTPS, and the README does not say so. The container serves plain HTTP on :8080. Document a reverse proxy setup, or add `TLS_CERT` and `TLS_KEY` options.
- [ ] **Per-IP blocking can lock out a whole classroom.**
  - `getIP` uses `RemoteAddr`, so behind a proxy or school NAT all users share one IP.
  - "Lesson not found" counts as a failed attempt, so a few students mistyping a lesson ID trigger a temporary block, and 20 attempts trigger a permanent block that lasts until restart.
  - Count only wrong system codes, honour `X-Forwarded-For` from a trusted proxy, and do not permanently block student attempts.

## 2. Security

- [ ] **Admin and tutor auth.**
  - The `admin_access` cookie holds the raw system code, with no HttpOnly, Secure or SameSite flags.
  - The system code is sent as a URL query parameter, so it ends up in logs and browser history.
  - The default code is `admin`, and `docker-compose.yml` hard-codes it.
  - Use an HMAC-signed session cookie and a POST login form. Refuse to start with the default code.
- [ ] **XSS.** `static/app.js` has 12 `innerHTML` uses that interpolate student names, callsigns and transcripts without escaping. A student named `<img onerror=...>` runs script in the tutor's browser. Use `textContent` or an escape helper.
- [ ] **Template injection into JS.** `templates/student.html` and `templates/tutor.html` place values inside JS string literals. This breaks on quotes. Use `{{.X | js}}` or `data-` attributes.
- [ ] **State-changing GET requests.** `/admin/block`, `/admin/unblock` and `/admin/toggle-perm` change state on GET, so they are open to CSRF. Use POST with a CSRF token.
- [ ] **Lesson ID and zip handling.**
  - The lesson ID is used unsanitised in `logs/lesson_%s_<ts>.zip`, which is a path-traversal risk.
  - The zip URL is concatenated into JSON unescaped.
  - Restrict lesson IDs to `[A-Za-z0-9_-]{1,32}`, and build JSON with `json.Marshal`.
- [ ] **No input limits.** There are no length caps on names, callsigns or frequencies, and no cap on how many frequencies an Open-lesson student can create. `ActiveRecordings` grows without bound while a PTT button is held. Add limits and a maximum recording length.
- [ ] **Restricted lessons are not enforced.** `assign_frequency` does not check that the frequency is in the tutor's list. A student can also queue unlimited pending callsign requests.
- [ ] **Remove `/run-tests`.** `runTestsHandler` runs `go test` inside the production container. That image has no Go toolchain and no test files, so it cannot work, and exec from an HTTP handler is risky.
- [ ] **Mumble connection** uses `InsecureSkipVerify` and no server password.
- [ ] **WebSocket origin.** `CheckOrigin` returns true for everything. Restrict it to the request host.

## 3. Correctness bugs

- [ ] **Recordings play at the wrong speed.** `saveAudio` writes a WAV header at a hard-coded 44100 Hz, but the browser records at the `AudioContext` sample rate, usually 48000. Send the sample rate from the client in the join message and use it.
- [ ] **PTT audio is lost on disconnect.** A student who disconnects mid-PTT never has their recording saved or logged, and `ActiveRecordings` is not cleaned up.
- [ ] **"End exercise" sends the wrong audio format.** `end_ex` sends a WAV file from espeak-ng down the binary channel, but the client treats every binary frame as raw Int16 PCM. Strip the 44-byte header and resample, or use the client-side `tts_broadcast` path.
- [ ] **Stuck PTT state.** `end_ex` and `clear_frequencies` clear `ActiveTransmitters` but do not reset `IsPTTing`, so students can stay stuck in a transmitting state.
- [ ] **Tutor list is wrong.** `TutorInfo` has no `is_main` field, but `app.js` reads `t.is_main`. "(Main)" never shows and every tutor, including the main tutor, gets a Demote button.
- [ ] **Goroutine leak.** A writer goroutine is started per join and `sendChan` is never closed, so each disconnect leaks one. A repeated join starts extra writers.
- [ ] **Fake transcripts.** The `ProcessSTT` stub prepends "(Speech detected on server)" to real transcripts in the logs. Remove it or put it behind a flag.
- [ ] **Mumble backend is not wired in.** `Broadcast()` is never called, so `AUDIO_BACKEND=mumble` has no effect, although the README describes it as a working option. Either finish it or mark it experimental. Compose always starts the Mumble container even in WebSocket mode, and uses the `latest` tag.
- [ ] **Unbounded memory.** Ended lessons stay in the `lessons` map forever, `sm.Stats` grows per IP, and `Lesson.Logs` is unbounded. Expire ended lessons and cap log sizes.
- [ ] **Templates are re-parsed on every request** and use `template.Must` at request time. Parse once at startup.
- [ ] **Callsign requests.** Approval and denial are not logged, and the student is not told the outcome.
- [ ] **Main tutor disconnect ends the lesson immediately,** with no grace period for a brief network drop.
- [ ] **`ScriptProcessorNode` is deprecated.** Move to `AudioWorklet`.

## 4. Build, repo and deployment

- [ ] Remove the committed 13 MB `main` binary from git and add it to `.gitignore`.
- [ ] Run `gofmt -w .`. `gofmt -l` currently lists `main.go`.
- [ ] Run `go mod tidy`. It currently changes `go.mod`, because gorilla and gumble are marked `// indirect` although they are imported directly.
- [ ] Dockerfile:
  - Build with `CGO_ENABLED=0` and `-ldflags="-s -w"`.
  - Pin the `alpine` tag.
  - Run as a non-root user.
  - Add a `HEALTHCHECK` and a `/healthz` endpoint.
  - Add `VOLUME /app/logs`. Without it, recordings are lost when the container is recreated.
- [ ] `docker-compose.yml`:
  - Remove the obsolete `version:` key.
  - Add a logs volume and `restart: unless-stopped` for `app`.
  - Move `SYSTEM_CODE` to an env file.
  - Make Mumble an optional profile and pin its image.
- [ ] `main.go`:
  - Read the port from a `PORT` environment variable.
  - Use an `http.Server` with read, write and idle timeouts.
  - Shut down gracefully on SIGTERM.
  - Log startup configuration without secrets.
- [ ] README: document HTTPS, the `logs` volume, supported browsers (speech recognition is Chrome-only), and the real status of the Mumble backend.

## 5. Tests

`go test -race` passes with 4 tests, but `TestCallsignUniqueness` tests a copy of the logic and not the real code.

- [ ] Move each WebSocket message case into a `Lesson` method (for example `AssignCallsign`, `SetPTT`) so tests exercise real code.
- [ ] Table tests for lesson-type rules (fixed, restricted-freq, open) and for callsign verification.
- [ ] WebSocket integration tests with `httptest` and gorilla `Dial`:
  - A student join cannot become a tutor.
  - Only one transmitter per frequency.
  - Audio fan-out only reaches the same frequency.
  - A rejoin keeps state.
  - A tutor join without a valid token is refused.
- [ ] Unit tests for `saveAudio` (WAV header and sample rate), `generateZip` contents, path-traversal rejection in the download handler and lesson IDs.
- [ ] Fuzz test for the `TUTOR|target|` frame parser.
- [ ] Load test for the "4 lessons x 12 students" claim: 48 WebSocket clients sending 4096-sample frames.
- [ ] CI with GitHub Actions: `gofmt -l`, `go vet`, `staticcheck`, `go test -race`, `govulncheck`, and a Docker build.
- [ ] One Playwright smoke test: join as tutor and student, check that PTT state changes.

## 6. Interface and usability

Student view:

- [ ] Persistent connection state (Connecting, Reconnecting, Offline).
- [ ] Mic level meter and a "test my mic" step before joining.
- [ ] PTT button disabled with a visible reason ("No callsign", "Frequency busy", "Mic not allowed").
- [ ] Channel-busy tone and a roger beep on release.
- [ ] Screen wake lock, larger touch targets, and an iOS Safari audio-unlock step on first tap.

Join page:

- [ ] Inline errors instead of a redirect with a query string.
- [ ] Remember the last name and lesson ID.
- [ ] Join by link or QR code, for example `/s/ABC123`.
- [ ] Auto-generated short, case-insensitive lesson codes to avoid typos.

Tutor view:

- [ ] Per-student volume and mute controls.
- [ ] Latching "monitor" toggle in place of tap-and-hold. Hold is fiddly on touch, and `ontouchstart` with `preventDefault` blocks scrolling.
- [ ] Touch support for assigning students: HTML5 drag-and-drop does not fire on touch, so add tap-to-select then tap-target.
- [ ] Replace `confirm()` with proper dialogs, and add an undo toast for the destructive "clean" buttons.
- [ ] Show frequency occupancy and time since last transmission.
- [ ] Keyboard shortcuts.

Accessibility:

- [ ] ARIA live regions for receiving and transmitting. Do not rely on red and green alone.
- [ ] Focus management in dialogs, and reduced-motion support.

## 7. Session management and monitoring

- [ ] Admin lesson list: lesson age, last activity, connected tutors and students, active transmitters, and a mic-permission summary.
- [ ] Admin actions: end a lesson, message a lesson, kick a user.
- [ ] Auto-expire idle lessons after a configurable time. Add maximum lesson and student caps.
- [ ] Structured logging with `slog` (lesson ID, user ID, event). `app.log` is gitignored but never written.
- [ ] Prometheus `/metrics`: active lessons, connections, dropped audio frames (the full-buffer branch in `sendMessage`), PTT durations, WebSocket reconnects.
- [ ] Rotate and prune `logs/` by age and size.
- [ ] Warn tutors when a student's send buffer overflows (lagging client).
- [ ] Snapshot lesson state (frequencies, callsigns, settings) to disk so a server restart does not wipe a live lesson.
- [ ] Main-tutor handoff: allow ownership transfer, and elect a new main tutor if the current one drops.
- [ ] Per-lesson join PIN or lock, with late joiners held in a waiting list for approval.
- [ ] Post-lesson export: CSV, per-student summaries, and retention-based cleanup of old zips. The existing zip and `timeline.html` are a good base.

## 8. Feature ideas for students and tutors

- [ ] **NATO phonetic alphabet quick popup.** A floating button or key (`N`) opening a grid of the alphabet with digit pronunciations (niner, fife, tree). Include a type-to-spell tool that converts text to phonetics. Make it work offline.
- [ ] Quick-reference panel: prowords (Over, Out, Roger, Wilco, Say again, Break), Q-codes, message format card, callsign cheat sheet.
- [ ] Lesson scripts and scenario presets: tutor-defined exercises with a "next" button, and one-click setup of frequencies, callsigns and lesson type.
- [ ] Feedback tools: tutor notes pinned to a transmission, a flag or thumbs-up per student, and a transcript match against an expected phrase.
- [ ] Practice mode: a student can rehearse alone against an auto-responding bot, or play back their own transmission.
- [ ] Realism controls: tutor sliders for noise, static, range and fading.
- [ ] Editable transcripts. Consider server-side speech-to-text (for example Whisper), because the browser speech API is Chrome-only and unreliable.
- [ ] Extra roles: net control and a read-only observer.
- [ ] Request-to-talk queue for busy nets.
- [ ] Text channel: tutor private message to a student, and a pinned announcement banner.
- [ ] Lesson timer and a visible UTC clock.

## Suggested order

1. Fix the student-as-tutor bug, add `defer` and `recover`, add rejoin, document HTTPS. Add WebSocket integration tests alongside.
2. Fix XSS, the cookie and POST admin actions, input limits; remove the test runner and the committed binary.
3. Fix the sample-rate and `end_ex` audio bugs, then the `is_main` and PTT state bugs.
4. Docker volume, healthcheck and CI, then monitoring.
5. NATO popup and quick-reference panel.
