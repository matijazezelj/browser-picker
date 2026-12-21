# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.4.4] - 2026-12-21

### Fixed

- When a profile fails, a browser-only fallback no longer selects another
  profile of that browser. Explicit profile and private fallbacks still work.
- On Linux the last-resort browser now respects `exclude` and reuses the
  installed browser list without reading profiles again.

## [0.4.3] - 2026-12-21

### Fixed

- On macOS, the Homebrew command now finds Browser Picker.app through
  its symlink. `--init-config` can copy the bundled example, `--version`
  reports the installed version, and `--set-default` locates the app.

## [0.4.2] - 2026-12-19

### Changed

- The macOS app is now signed with Developer ID and notarized by Apple.
  The ZIP includes the app with its notarization ticket attached.
- Upgrading from an ad-hoc or locally signed build may require you to
  grant Accessibility and Automation permissions again.
- Homebrew users can run `brew upgrade --cask matijazezelj/tap/browser-picker`.

## [0.4.1] - 2026-12-18

### Fixed

- A failed or unavailable private window no longer sends the link to an
  ordinary window. Explicit alternatives in a list still work in order.
- A regular profile named Private now has its own reference, such as
  `Firefox:profile:Private`. Check `--list` for the exact spelling.
- `remember_last = false` disables saving picks as well as preselection.
- `--check` and `--list` report what happens with one or zero targets.
- On macOS, timed-out launches are reported without opening the link twice.
- Safari checks the new window and its blank tab before loading a link.
  Multiple new windows or an unexpected profile stop the launch.
- `--set-default` checks HTTP and HTTPS separately on macOS and requests
  only the missing associations.

## [0.4.0] - 2026-11-04

### Breaking

- A config that uses the new `[[rule]] urls` key cannot be read by 0.3.0 or
  earlier: they reject `urls` as an unknown key, and while the config has an
  error every link opens in the `fallback` browser. When one config is shared
  between machines, upgrade all of them before adding a `urls` rule. Configs
  without `urls` work unchanged.

### Added

- `[[rule]] urls`: regular expressions (ICU syntax, as `NSRegularExpression`)
  searched, unanchored and case-sensitive, in the whole link as received. A
  rule needs `hosts` or `urls` or both, and matches when any host glob or any
  URL pattern does; first match in file order still wins. An invalid pattern
  is a config error with a line number. `--list` and `--check` show the
  patterns after the host globs.

### Fixed

- A Chromium `Local State` or Firefox `profiles.ini` that is there but cannot
  be read or understood (on macOS, usually for want of Full Disk Access) no
  longer quietly shows the browser without profiles: a notification on each
  link and a `warning:` line in `--list` and `--check` name the browser, the
  file and the reason. A file that is missing (a browser never run) still
  means no profiles, silently.

## [0.3.0] - 2026-11-04

### Added

- Linux: one project, two front ends. The sources are split into
  `Sources/Core` (config, host parsing, rules, router, browser arguments,
  profile readers, the `--list` / `--check` text; Foundation only) and
  `Sources/macOS` (the app), with the Linux front end in `Sources/Linux`. The
  shared tests run on macOS and on x86_64 and arm64 Linux in CI.
- A rule's `open`, and `fallback`, take a list of references as well as one:
  `open = ["Safari:Work", "Google Chrome:Work"]` opens the first that exists
  on this machine, so one config serves several machines and both systems.
  `--list` shows which entry a list resolves to.
- `[picker] command`, the Linux menu program as an argument list (run without
  a shell, dmenu protocol). The macOS app ignores it.
- Releases also carry `browser-picker-<version>-linux-x86_64.tar.gz` and
  `-linux-aarch64.tar.gz`, each with a `.sha256`.
- `browser-picker --target REF --open URL` (Linux) opens a link in the given
  target, or the first that exists of a list (`--target '["Safari:Work",
  "Firefox"]'`), skipping the rules and the menu. A reference that names
  nothing here is reported in a notification (host only) and the menu opens.
  The macOS app takes links only as Apple events and has no `--open`.
- `[picker] command`: exit status 127 means the menu is unavailable, and the
  auto-detected menus are tried next; any other non-zero status still
  cancels.
- Linux: `[picker] command` gets the link's host in `BROWSER_PICKER_HOST`
  and the preselected row (0-based) in `BROWSER_PICKER_SELECTED`, through its
  environment, never its argv.
- Linux: a `[picker] command` that cannot be started counts as exit status
  127 (menu unavailable).
- Linux: a desktop entry that only hands links on (`xdg-open`, `exo-open`,
  `gio`, `kde-open`, …) or that runs Browser Picker itself, also through a
  symlink, is never offered or used as a browser, so a link cannot loop back.
- Linux: a menu program that exits without reading its input no longer
  loses the link (a broken pipe is handled, not fatal).

### Changed

- `fallback = ""` (or `[]`) still means no fallback target, while an empty
  name inside a list, or an empty `open`, is an error with its line number.
- Chromium profiles without a `profiles_order` are sorted numerically
  (`Profile 2` before `Profile 10`) the same way on every system, rather than
  by the Finder's locale-aware order.
- `$XDG_CONFIG_HOME` is used only when it is an absolute path, as the XDG
  spec says; otherwise the config is in `~/.config`.
- README: upgrading from a release starts by quitting and removing the old
  copy. Unpacking over it merged the two versions' files, which breaks the
  code signature, and the running old copy kept handling links.

### Fixed

- The "opened … instead" notification named a plain-opened fallback by its
  file (`brave-origin`, the desktop file ID) instead of the browser's name
  ("Brave Origin"). Found testing on a Fedora desktop.

## [0.2.2] - 2026-11-04

### Added

- `--set-default` asks macOS to make the app the default browser, and
  `--init-config` writes the example config (now shipped inside the app) to
  `~/.config/browser-picker/config.toml` without overwriting one. A release
  install no longer needs the source tree or the Swift toolchain;
  `make set-default` uses the same code. `--help` lists the commands.

### Changed

- The README's install section leads with releases, step by step, and covers
  upgrading and uninstalling for both release and source installs.

- Release pages show that version's section of this changelog, and the
  release workflow refuses a tag that has none
  (`scripts/changelog-section.sh`).

### Fixed

- `make install` did not recognise an upgrade signed with the same
  certificate: it read the designated requirement only from stdout and only
  in its ad-hoc form, so for a certificate-signed app it was empty. It
  printed "allow Browser Picker again" instead of "the existing grants still
  apply", and switching between two certificates would not have reset the
  old grants.

### Removed

- `scripts/set-default-browser.swift`, replaced by `--set-default`.

## [0.2.1] - 2026-11-04

### Fixed

- `make install` kept an existing build after a signing identity was created
  (or `SIGN_IDENTITY`/`CODESIGN_FLAGS` changed): the checksum covered the
  signing settings, but nothing told make to rebuild. They are now compared
  when the Makefile is read and a change forces a rebuild.

## [0.2.0] - 2026-11-04

### Security

- Only `http` and `https` links with a valid host are accepted. Before,
  any text a local app sent as a GetURL Apple event was taken as a link if
  `URL(string:)` parsed it. That included text with no scheme, such as
  `--renderer-cmd-prefix=/tmp/x`: it showed the menu, and picking a Chromium
  or Firefox profile or private window put it on the browser's command line
  as a switch, and some Chromium switches run commands. `javascript:` links
  were opened in Safari as a tab URL. Such text is now rejected before any
  rule or the menu. Nothing opens, and the notification does not repeat the
  text.
- The launcher checks again, and it never passes an argument that starts
  with `-` as the link, nor a Firefox profile name that does.
- `.html` and other files from the Finder are opened only through
  LaunchServices with the file URL, never on a browser's command line.
- Notifications name the link's host, never the full URL, and the URL is
  stripped from error texts. They were posted with the text on osascript's
  command line, where `ps` and EDR tools could see it; the text now goes in
  on standard input.

### Added

- GitHub Actions: CI builds, tests and smoke-tests every push and pull
  request on Apple silicon; pushing a `v*` tag publishes a release with the
  zipped app and its SHA-256.
- `SECURITY.md`: how to report a vulnerability privately, the threat model
  (what the app does and does not do with the links it sees), and the
  permissions it asks for and why.
- A Privacy section in the README: no network access, no telemetry, what is
  stored locally, and what the Automation and Accessibility grants allow.
- CI fails when the app links a networking framework, imports networking,
  socket, DNS or dynamic-lookup symbols, or its sources name an unexpected
  helper tool or a URL outside the example domains.
- `scripts/create-signing-identity.sh` creates a self-signed code-signing
  identity, "Browser Picker Local", in the login keychain. `make` signs with
  it when it exists, so the Accessibility and Automation grants survive
  rebuilds. `make` warns when it signs ad hoc.
- When Accessibility is missing, Browser Picker opens System Settings at
  Privacy & Security > Accessibility and notifies once per code signature
  instead of on every link; the link still opens in the fallback. When a
  grant was given to an earlier signature, the notification says it went
  stale.
- Releases are signed with a Developer ID certificate under the hardened
  runtime, notarized and stapled when the repository has the signing
  secrets; otherwise they stay ad hoc, and the release notes say which.
- `CODESIGN_FLAGS` make variable, and `Resources/BrowserPicker.entitlements`
  with the Apple Events entitlement that hardened-runtime builds need.
- `Tests/HostTests.swift`: IDNs both ways, trailing dots, case, ports,
  userinfo tricks, IPv4 and IPv6 literals, malformed links and other
  schemes, wildcard boundaries.
- `Tests/RouterTests.swift`: every routing and failure path with a fake
  launcher (broken config, no targets, a rule naming a missing target, a
  single target, cancel, the launcher failing after a rule match and after a
  picker accept, the fallback failing, nothing able to open), checking each
  time that nothing is tried twice, this app is never handed the link, and
  every failure is reported.

### Changed

- `make install` resets the old permission grants only when the code
  signature's designated requirement changed, rather than on every ad-hoc
  install, so a stable identity keeps them.
- Host matching has one documented canonical form, applied to both the
  link's host and every rule pattern: lowercase, IDNs in punycode (a rule in
  either form matches a link in either form), trailing dots stripped, port
  and userinfo stripped, IPv6 without brackets, percent-escapes decoded.
- Rules apply only to `http`/`https` links with a valid host. Anything else
  is rejected (see Security).
- Routing and the fallback chain moved out of `AppDelegate` into
  `Sources/Router.swift`, with host parsing in `Sources/Host.swift`.
- The fallback notification now says where the link actually went, lists
  every step that failed, and is shown even when the fallback recovered.
- `--list` and `--check` warn about a pattern like `*example.com`, which also
  matches `badexample.com`. `--check` runs the app's entry check first and
  reports a rejected link with `opens: nothing` and exit status 3.
- The missing-Accessibility notice is gated by its error case, not by the
  notification text. The text-based gate never matched once the router
  prefixed errors with the target name, so the notice was posted on every
  failure.

### Fixed

- A non-http(s) link was routed by whatever its text looked like:
  `mailto:a@example.com` matched rules for `example.com` (the part after
  the `@`), and `javascript:…` matched a catch-all `*`. A link with no host
  (`https://`) was matched as `https`.
- `https://trusted.example%40evil.example/` was matched as the raw text
  `trusted.example%40evil.example`, so a pattern such as `trusted.example*`
  matched a link no browser opens. It now matches no rule.
- An IDN rule written in Unicode (`bücher.example`) never matched, because
  macOS hands links over in punycode; a percent-encoded host
  (`b%C3%BCcher.example`) matched neither form.
- `http://[::1]:8080/` was matched as `[::1]`, brackets included, which no
  plain pattern can match (`[` starts a character class in a glob).
- A trailing dot (`example.com.`) defeated every rule for the host.
- A host with an empty label (`.example.com`) matched `*.example.com`.
- A failed plain target (such as `Safari` with no profiles) was opened a
  second time by the plain-fallback step. A failed target is not retried now.
- The notification said "Opened in <fallback> instead" before the fallback
  had been tried, so when it failed too there were two contradictory
  notifications. There is now one, sent once the outcome is known.

## [0.1.0] - 2026-11-04

First public release.

### Added

- Default-browser app that routes each `http`/`https` link by rules, or asks.
- Rules: host globs (`fnmatch`) on the bare host, first match wins, mapped to
  `Browser:Profile` references.
- A menu under the mouse cursor (or centred) listing every browser and
  profile, with the last pick preselected, number keys, arrow keys,
  `Ctrl-P`/`Ctrl-N` and type-to-select.
- Option-click to skip the rules and always show the menu.
- Discovery of Safari, Chromium-family and Firefox-family profiles, and
  private windows; Arc and Opera as single plain entries.
- A fallback browser, with a notification, whenever routing or opening fails.
- A small TOML-subset config with line-numbered errors, re-read on every link.
- `--list`, `--check URL` and `--version` command-line modes.
- `make build`, `test`, `install`, `uninstall`, `set-default` and `clean`.
