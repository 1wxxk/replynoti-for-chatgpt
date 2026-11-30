# Compatibility and beta test plan

## Target

- Windows 11 x64, standard interactive console session.
- Packaged unified ChatGPT/Codex app (OpenAI.Codex), Chat mode.
- Known Korean and English accessibility labels.

## Release gate

Before claiming broad compatibility, test a clean Windows user or VM and at least one independent physical PC.

| Case | Expected |
|---|---|
| First install, no Python/Rust | Install, test toast |
| Long reply while another app is active | One notification after generation ends |
| Short reply | Best-effort notification |
| Preview disabled | Generic status, no reply extraction |
| Preview explicitly enabled | Bounded local excerpt or generic fallback |
| Sensitive preview or changed chat | Generic status |
| Manual stop | Generic generation-ended status; no claim of verified success |
| Native completion notification | Best-effort skip |
| Switch chat mid-reply | Avoid reporting the previous chat as completed |
| ChatGPT closed / Work mode | No false notifications |
| English and Korean UI | Correct detection with known labels |
| Minimized window and sleep/resume | Document actual behavior |
| Auto-start after sign-in, uninstall | One watcher, then clean removal |

Only the current Windows 11 Korean x64 host is available for direct testing during preparation. Other environments remain unverified. A clean data directory on the same host is not equivalent to a clean OS or separate computer.

## Smart notification regression tests

- While generating, type a draft for more than the completion grace period: no completion notification before the current reply's completion indicators are present.
- Smart mode: a freshly verified matching completed turn in the foreground is dropped regardless of idle time. A separately observed foreground transcript with a different uniquely selected sidebar title is treated as another view after the existing 600 ms stability gate. Unknown identity falls back to the existing idle policy.
- New generation or conversation change while held: discard the stale alert.
- Background-only mode skips focused completions; Always ignores focus. Test notifications bypass the timing rule.
- A previously completed turn must not be mistaken for the current response.

State-machine and timing policies have unit tests; live UI variations and independent PCs still require manual validation.

## Report format

Windows build, app version, UI language, window state, action, expected behavior and actual behavior. Include only reviewed diagnostic logs; no conversation content.

## Click-to-open beta.3

| Case | Expected |
|---|---|
| Notification click with a valid ticket | Bring the original ChatGPT window forward; open the uniquely matched conversation if safe |
| Duplicate title or changed runtime ID | No conversation switch |
| Active generation or draft | No conversation switch |
| Invalid, expired or reused ticket | Reject |
| Watcher restart | Previous activation tickets invalid |
| UIA element invalidation | Reacquire elements, verify selection |

The private predecessor passed a manual A → B → A test on the current host. The public package uses an independent protocol and settings; end-to-end clicking and other-PC navigation still require beta testing.

## Settings beta.4

- Native Windows tray and settings window; no separate GUI runtime.
- Default previews on, installer -NoPreview option, persistent local configuration.
- Custom PNG/ICO import, icon reset, custom WAV or silent mode, start-at-sign-in toggle.
- Verify tray and settings behavior on different DPI, Windows languages, Explorer restarts, and clean PCs before declaring general compatibility.

## Installed asset import beta.5

Known resources in the publisher-identified unified Windows package are supported. Missing package or changed resource filenames return an error and retain manual file selection. No guarantee of compatibility with future app updates or of matching the currently selected native sound.

## Beta.8 distribution

EXE and portable registration flows passed isolated-name smoke tests on the development host. Independent clean Windows 11 PC, live notification and GUI installer visual tests remain unverified. Portable mode stores settings beside the executables; Windows notification and shortcut registration are still required.

## Foreground suppression

Background-only mode treats the watched window, its owned windows, the same process, and other recognized official ChatGPT windows as foreground. A different foreground window must remain consistently observed for at least 600 ms before delivery; unknown focus holds rather than sends. Focus and current settings are rechecked immediately before Windows toast submission and before a custom notification sound. Manual test notifications intentionally bypass the mode. A focus change after Windows accepts a toast cannot retroactively prevent its display. Regression tests cover classification, transient switches, returning to ChatGPT, and smart/always policy; a live reproduction of the reported false-positive scenario is still pending.

## Beta.9 visual and installer changes

The application icon is a new scalable, original chat-bubble and notification-dot design. The native NSIS installer consolidates the options into one branded screen, keeping the fixed per-user path. Fresh installs can choose reply previews and startup; upgrades preserve preferences and custom assets unless startup is explicitly changed. The UI was captured on an isolated desktop. Clean install, settings-preserving upgrade, uninstall and portable registration smoke tests passed with a separate identity. Live notification regression testing on another PC remains pending.

## Beta.10 installer and icon

The branded WPF setup UI uses the settings application's light/dark palette, rounded controls, and a 512-pixel icon source instead of the old scaled NSIS bitmap. The same NSIS installation and removal scripts remain responsible for registration and settings-preserving upgrades. Interactive setup options (startup enabled and previews disabled) passed a separate-identity Windows smoke test; silent upgrade, uninstall, and portable registration also passed. The actual setup executable was visually captured on an isolated desktop. Additional display scaling and independent Windows PC testing remain pending. The icon is a stroke-based vector with a taller bubble and nine ICO resolutions (16–256 px).

## Beta.11 icon rendering

The dimensional SVG master is used at 40 px and above, including the 512 px installer logo and 256 px app/notification PNG. The simplified, thicker-stroke SVG is rendered directly at 16, 20, 24, and 32 px for small Windows ICO frames. The reproducible Build-Icons.ps1 pipeline synchronizes the app and installer assets. Both masters were audited and the resulting ICO frames visually checked. Additional independent-PC and display-scaling validation remains pending.

## Beta.12 conversation-aware smart notifications

Matching UIA transcript and user-turn runtime IDs suppress notifications in Smart mode, even after the idle threshold. Different foreground views require distinct transcript IDs and different uniquely selected sidebar titles. These are transient view identifiers, not persistent ChatGPT conversation IDs. Hidden conversations are not monitored independently; switching away mid-generation can cause a missed notification. Always and Background-only retain their earlier policies. The General settings update button opens GitHub Releases (including prereleases) for manual download. External startup registrations are preserved during settings saves and managed installed upgrades; use the external startup manager to disable them. Independent-PC and live multi-window testing remain pending.
