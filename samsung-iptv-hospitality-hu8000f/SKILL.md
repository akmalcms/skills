---
name: samsung-hospitality-tv
description: "Use when building or reviewing the Samsung HU8000F hospitality TV integration: the Tizen Web Application (.wgt) TV client and the Laravel side that feeds it. Trigger on Samsung Smart TV / hotel TV / hospitality display work, Tizen web apps, config.xml privileges, webapis (productinfo, network, avplay, appcommon, tvinfo) or tizen namespaces (tvinputdevice, tvwindow, application, systeminfo), Tizen Studio certificate profiles, DUID and Developer Mode device testing, remote-control D-pad key handling, the room-state API contract consumed by a TV, hospital admission/transfer/discharge webhooks that drive a room display, patient-data minimisation before anything reaches a TV, and IPTV/headend handoff decisions. Also use before promising any TV-side capability (auto-launch at power-on, fleet install, input/channel switching, multicast or DRM playback) so it gets marked untested rather than assumed."
---

# Samsung HU8000F Hospitality TV Integration

## Scope

This file guides development of a hospital room welcome-screen proof of concept
for Samsung HU8000F Hospitality UHD TVs. Laravel receives hospital admission,
transfer, and discharge events, selects TV-safe fields, and exposes a minimal
room payload. A signed Tizen Web Application displays that payload at startup
and then returns the guest to the property's existing IPTV experience.

## Confirmed platform facts

- Build the TV client as a Tizen Web Application: HTML, CSS, and JavaScript,
  packaged and signed as `.wgt`.
- Laravel runs on the server. It does not run on the television.
- Use Tizen Studio with the Samsung TV extension, or Samsung's supported VS Code
  extension and CLI workflow.
- Design the application UI at **1920×1080, 16:9**. Samsung's General
  Specifications table lists the application resolution as
  `1920x1080 (All models)` while video is `3840x2160 (4K UHD models)` — a 4K
  panel does not make the HTML application canvas 3840×2160.
- Do not use Apps2Samsung, Android APKs, or an external player unless the agreed
  architecture changes.

## Target device: HU8000F

The proof of concept is tested on this model, so treat its published capability
list as the baseline and everything else as unverified.

Confirmed from the Samsung Singapore spec sheet for the 85" variant
(`HG85U800FAWXXS`; the family also ships in 43", 50", 55", 65", and 75"):

| Spec-sheet line | Value | Why it matters here |
| --- | --- | --- |
| TEP API | Yes | Tizen Enterprise Platform is available on this model. "TEP" is Samsung's own name for it — the HU8000F page uses it verbatim. |
| Samsung LYNK Cloud | Yes | The likely `.wgt` distribution and remote-management path. Licensed separately; confirm the property actually bought it. |
| Samsung LYNK DRM | Yes | The hospitality DRM the headend most likely uses. Relevant to the AVPlay handoff branch. |
| Power On Mode | Yes | The hospitality setting nearest to "launch something at power-on". Does **not** by itself prove a custom `.wgt` can be the power-on target. |
| USB Cloning | Yes | A fleet-provisioning path that does not need LYNK Cloud. |
| Hotel Channel List / Channel Menu Display / My Channel | Yes | The existing IPTV experience the app must hand back to. |
| Security Mode | Yes | May restrict developer actions; check it is not blocking installs during testing. |
| IP Control, Ex-Link (RS-232C), RJ12/IR Pass Through | Yes | Integrator-controlled switching paths that exist outside the web app. |
| Ethernet (LAN) ×1 + Ethernet Bridge (LAN-Out) | Yes | TVs may be daisy-chained; factor this into the per-device network and token plan. |
| Wi-Fi 5 built-in, Bluetooth 5.2 | Yes | Prefer wired for a fixed room install. |
| Panel resolution | 4K 3,840×2,160 | The **panel**, not the app canvas. Still design at 1920×1080. |
| HbbTV | 2.0.3 | Present, but not the delivery mechanism for this app. |
| Tuners | DVB-T (T2 Ready), analog | Confirms an RF path exists alongside whatever IPTV is in use. |

Platform version is an **inference, not a documented fact**. Samsung's TV Model
Groups table covers consumer lineups only and lists no `HG`/HTV models; the
consumer sibling `U8000F` sits in `25TV_BASIC1` → 2025 → **Tizen 9.0**, SDK
"TV Extension 9.0 or higher". Assume Tizen 9.0 for tooling setup, then read the
real values off the TV before relying on any version-gated behaviour:

```js
tizen.systeminfo.getCapability('http://tizen.org/feature/platform.version');
webapis.productinfo.getFirmware();
webapis.productinfo.getModelCode();
```

Record what the device actually reports and correct this section.

## Important boundary

Samsung's public API documentation describes APIs available across TV, HTV,
signage, AV, and B2B products. An API appearing in the public reference is not
proof that every method is enabled on every HU8000F firmware, hospitality mode,
sales region, or partner privilege level.

Never promise these functions until tested on the customer's physical TV:

- automatic app launch at TV power-on;
- installation across a fleet;
- changing the active input or IPTV source;
- returning from the app directly to a particular IPTV channel;
- virtual standby or remote power control;
- multicast/RTP playback and hospitality DRM;
- privileged or partner-level TEP APIs.

Confirm whether these are configured through TEP, LYNK Cloud, the Hospitality
Menu, the IPTV/headend integrator, or a Samsung partner interface.

## Architecture

```text
Hospital system
    -> signed webhook
Laravel 13
    -> validate, map room, select safe fields, store active room state
    -> authenticated HTTPS room-state endpoint
HU8000F Tizen Web App
    -> show room number and generic welcome message
    -> expire locally to a generic screen if the server cannot be reached
    -> exit or invoke the verified IPTV handoff mechanism
Existing IPTV/headend
```

Laravel is the security boundary. The TV must never receive the complete
patient record.

## Samsung API reference for this project

Load Samsung Product APIs before application code:

```html
<script src="$WEBAPIS/webapis/webapis.js"></script>
```

| Need | API / namespace | Intended use | Requirement / caution |
| --- | --- | --- | --- |
| Remote keys | `tizen.tvinputdevice` | Register non-mandatory keys and handle D-pad interaction | Add `http://tizen.org/privilege/tv.inputdevice`. Arrow, Enter, and Back are mandatory keys. Register other keys before relying on them. |
| Exit/hide app | `tizen.application.getCurrentApplication()` | Call `exit()` after the welcome period, or `hide()` only if the verified flow needs backgrounding | Exiting does not guarantee a return to the desired IPTV channel. Test actual hospitality behaviour. |
| TV identity | `webapis.productinfo` | Read model code, firmware information, and DUID where exposed | Add `http://developer.samsung.com/privilege/productinfo`. A DUID or MAC address identifies a device but is not an authentication secret. |
| Network state | `webapis.network` | Detect connection type/status and read available network information | Add `http://developer.samsung.com/privilege/network.public`. Some methods are partner-only; do not request partner privileges without Samsung approval. |
| Platform capability | `tizen.systeminfo` | Inspect supported capabilities and selected system properties | Query capability support before optional behaviour; catch `WebAPIException`. |
| TV settings | `webapis.tvinfo` | Read documented TV settings only when the PoC requires them | Add `http://developer.samsung.com/privilege/tvinfo`. Some setters may be restricted or unsuitable in hospitality mode. Avoid changing hotel settings during normal app operation. |
| Embedded TV source / PiP | `tizen.tvwindow` | Show an available TV signal within the web application if the confirmed design needs it | Add `http://tizen.org/privilege/tv.window`; source availability and HTV behaviour must be tested. This is not proof of IPTV channel control. |
| App-controlled streaming | `webapis.avplay` | Play a confirmed unicast/adaptive stream inside the app | Protected playback additionally needs `http://developer.samsung.com/privilege/drmplay`. Use only if the IPTV provider supplies a compatible URL and codec/DRM profile. Do not assume AVPlay can consume the property's existing multicast or LYNK-DRM headend feed. |
| Screensaver | `webapis.appcommon` | `setScreenSaver(webapis.appcommon.AppCommonScreenSaverState.SCREEN_SAVER_OFF)` only while necessary, then restore `SCREEN_SAVER_ON` | No privilege is documented for this method. Always restore state and avoid leaving the screen permanently awake. |

Every API in this table documents `Supported Devices: TV HTV Signage`, so none is
excluded from hospitality displays at the documentation level. That is a
documentation-level statement about the API family, not a guarantee about
HU8000F firmware, hospitality mode, or region — the boundary above still applies.

Do not add AVPlay, TVWindow, TvInfo, filesystem, download, microphone, voice,
advertising, billing, or other privileges “just in case.” Add an API only after a
PoC requirement and target-TV test justify it.

## Minimal `config.xml` direction

Start with the TV web application template generated by Samsung's tooling. Keep
the generated package/application IDs and schema declarations. Add only the
network access and privileges actually used:

```xml
<access origin="https://tv-api.example.test" subdomains="false"/>

<tizen:privilege name="http://tizen.org/privilege/internet"/>
<tizen:privilege name="http://tizen.org/privilege/tv.inputdevice"/>
<tizen:privilege name="http://developer.samsung.com/privilege/productinfo"/>
<tizen:privilege name="http://developer.samsung.com/privilege/network.public"/>

<tizen:setting
    screen-orientation="landscape"
    context-menu="disable"
    background-support="disable"
    encryption="disable"
    install-location="auto"
    hwkey-event="enable"
    pointing-device-support="disable"/>
```

Treat this as a starting fragment, not a complete manifest. Replace the example
origin. If the Samsung tooling or installed Tizen version generates different
settings, retain the generated supported form. Add `tv.window` only when the
application actually calls `tizen.tvwindow`.

## TV client rules

- Render a safe generic screen immediately; do not block first paint on the
  network request.
- Fetch fresh state from Laravel over HTTPS with a short timeout.
- Validate the response shape, `room_id`, `revision`, `issued_at`, and
  `expires_at` before rendering.
- If verification, parsing, authentication, or networking fails, show only the
  generic fallback. Never display stale guest content.
- Keep the last successful revision only if it contains no patient-identifying
  content and the hospital approves caching. Otherwise retain nothing after the
  current view.
- Use `AbortController` only after confirming browser-engine support, or provide
  a compatible timeout fallback.
- Catch both ordinary JavaScript errors and Tizen `WebAPIException` failures.
- Handle `visibilitychange`, application resume, network changes, cold boot,
  and repeat launch.
- Implement focus visibly for D-pad navigation. Do not assume mouse or touch.
- Treat Back according to the agreed UX. A long press is reserved by Samsung to
  force termination; do not register the long-press action.
- Do not embed Laravel admin credentials, webhook secrets, private patient
  data, database credentials, or reusable fleet-wide secrets in the `.wgt`.

## Laravel API contract

Use a versioned endpoint, for example:

```http
GET /api/tv/v1/room-state
Authorization: Bearer <per-device-token>
X-TV-Request-ID: <uuid>
Accept: application/json
```

Successful response:

```json
{
  "schema_version": 1,
  "device_id": "tv_01J...",
  "room_id": "WARD-A-012",
  "revision": 42,
  "state": "occupied",
  "display": {
    "room_label": "Room 012",
    "welcome_message": "Welcome. We wish you a comfortable stay."
  },
  "issued_at": "2026-08-10T09:00:00+08:00",
  "expires_at": "2026-08-10T09:05:00+08:00",
  "next_poll_seconds": 30
}
```

Safe empty response after discharge, transfer, unassigned device, or expiry:

```json
{
  "schema_version": 1,
  "device_id": "tv_01J...",
  "room_id": "WARD-A-012",
  "revision": 43,
  "state": "vacant",
  "display": {
    "room_label": "Room 012",
    "welcome_message": "Welcome"
  },
  "issued_at": "2026-08-10T09:03:00+08:00",
  "expires_at": "2026-08-10T09:08:00+08:00",
  "next_poll_seconds": 30
}
```

Recommended status handling:

| Status | TV behaviour |
| --- | --- |
| `200` | Validate and render the response. |
| `401` / `403` | Show generic state; stop aggressive retries; log locally without the token. |
| `404` | Treat as unassigned and show generic state. |
| `409` | Device-to-room assignment conflict; show generic state and alert operations. |
| `429` | Honour `Retry-After`; show generic state. |
| `5xx` / timeout | Show generic state and retry with capped exponential backoff plus jitter. |

Do not put a patient name in the default contract. Add a separately approved
display field only after the hospital's privacy owner defines the permitted
format, purpose, retention, clearing behaviour, and audit requirements.

## Authentication and webhook security

- Provision one revocable token per TV. Never share one token across the fleet.
- Store only a hash of each TV token in Laravel, show the plaintext once during
  enrolment, support rotation, and record last use.
- Because packaged web-app secrets can be extracted, scope the token to one
  registered device and one room-state read endpoint. A reported DUID/MAC may be
  checked as an additional signal, never as proof by itself.
- Prefer short-lived credentials or a challenge/enrolment exchange if the
  HU8000F's tested browser/runtime supports the required cryptography safely.
- Do not assume browser mTLS or hardware-backed key storage without a successful
  physical-device test and Samsung confirmation.
- Sign hospital-system webhooks using HMAC-SHA-256 over a canonical payload plus
  timestamp and nonce. Use a short acceptance window and reject replayed nonces.
- Return success only after the event is durably accepted. Process mapping and
  TV-state updates idempotently using the hospital event ID.
- Log event IDs, device IDs, room IDs, revisions, outcomes, and timestamps; do
  not log full patient records or authorization headers.

## Data minimisation

Laravel may receive a complete patient record, but must reduce it before any TV
response is built.

Allowed by default:

- internal room identifier;
- human-readable room label;
- generic approved welcome text;
- occupancy state, revision, and expiry metadata.

Forbidden by default:

- diagnosis, medication, treatment, clinical notes, or appointment data;
- MRN, NRIC/passport number, date of birth, phone, email, or address;
- complete hospital-system payloads;
- patient name unless separately approved;
- staff-only or administrative information.

Transfer and discharge must atomically invalidate the previous room state.
Expiry is a second safety mechanism, not a replacement for processing those
events.

## IPTV handoff decision

Implement only the branch proven with the headend provider and physical TV:

1. **Exit to configured hospitality source:** preferred if the Hospitality Menu
   or TEP can define what appears after app exit.
2. **Show TV source with `tizen.tvwindow`:** consider only if the required source
   is discoverable and usable on the test TV.
3. **Play a provider URL with `webapis.avplay`:** consider only when the provider
   gives a compatible stream, codec, transport, and DRM specification. The
   HU8000F supports Samsung LYNK DRM; if the headend uses it, this branch needs
   the `drmplay` privilege and Samsung/integrator involvement, not just a URL.
4. **Integrator-controlled switch:** use the provider/LYNK/TEP mechanism when
   source selection is not available to an ordinary web app.

Do not simulate a successful handoff by opening an undocumented URI or sending
remote key codes.

## Build, signing, and device test

1. Install Tizen Studio and Samsung TV SDK, or Samsung's supported VS Code
   extension. Target **TV Extension 9.0 or higher** for a Tizen 9.0 (2025) TV;
   re-check against the version the device actually reports.
2. Create a Samsung certificate profile. A profile contains an author
   certificate and one or more distributor certificates.
3. Add the physical TV's DUID to the distributor certificate used for device
   testing.
4. Enable Developer Mode using Samsung's instructions.
5. Put the development machine and TV on the same permitted network.
6. Connect through Samsung's device tooling; the documented development port is
   `26101`.
7. Build, sign, install, run, inspect, and test on the HU8000F.
8. Protect and back up the author certificate and password. Losing the author
   certificate can prevent signing compatible updates under the same identity.

Emulator success is not acceptance. The physical hospitality configuration is
part of the test environment.

## Proof-of-concept acceptance tests

- Confirm exact model code, region suffix, firmware, Tizen version, network
  mode, hospitality mode, and management platform.
- App installs with the approved certificate and launches repeatedly.
- UI fills the screen correctly at the 1920×1080 application resolution.
- Each TV can access only its assigned room-state endpoint.
- Cold start displays a generic screen before the network response arrives.
- Admission/transfer/discharge events produce correct, idempotent revisions.
- A discharge or transfer clears prior content within the agreed maximum time.
- Timeout, invalid JSON, invalid expiry, `401`, `403`, `404`, `409`, `429`, and
  `5xx` all fail closed to the generic state.
- Network loss, Laravel restart, TV reboot, app restart, and clock skew do not
  expose stale data.
- Back/Exit and timer expiry perform the verified IPTV handoff.
- IPTV continues correctly with the real multicast/unicast transport and DRM.
- No secret, authorization header, or patient record appears in logs, package
  contents, browser inspection, or error screens.
- Previous `.wgt` and hospitality settings can be restored during rollback.

## Official Samsung references

### Product and hospitality

- [HU8000F Hospitality TV product page](https://www.samsung.com/sg/business/commercial-tvs/hotel-tv/hu8000f-uhd-4k-smart-hg85u800fawxxs/)
  — source for the target-device table above. Open the "Spec" tab; the
  Hospitality Feature block is the authoritative capability list.
- [Smart Hospitality Display](https://developer.samsung.com/smarttv/hospitality-display)
- [Smart Hospitality Display introduction](https://developer.samsung.com/smarttv/develop/htv-introduction.html)
- [Samsung Product API references for HTV](https://developer.samsung.com/smarttv/develop/api-references/samsung-product-api-references-htv.html)
  — renders its API list client-side. Fetching it non-interactively returns an
  empty shell, so read it in a browser and cite the individual API pages below
  instead.

### Setup and application development

- [Quick-start guide](https://developer.samsung.com/smarttv/develop/getting-started/quick-start-guide.html)
- [General specifications](https://developer.samsung.com/smarttv/develop/specifications/general-specifications.html)
  — the year-to-Tizen-version table (2025 → Tizen 9.0) and the
  `Application 1920x1080 (All models)` resolution row.
- [TV model groups](https://developer.samsung.com/smarttv/develop/specifications/tv-model-groups.html)
  — maps lineup to platform and SDK version. Consumer models only; no HTV rows.
- [Managing screen resolution](https://developer.samsung.com/smarttv/develop/guides/fundamentals/managing-screen-resolution.html)
- [Configuring TV web applications](https://developer.samsung.com/smarttv/develop/guides/fundamentals/configuring-tv-applications.html)
- [Tizen Studio](https://developer.samsung.com/smarttv/develop/tools/tizen-studio.html)
- [Connecting to a TV device](https://developer.samsung.com/smarttv/develop/tools/additional-tools/vscode/connecting-to-tv-device.html)
- [Creating certificates](https://developer.samsung.com/smarttv/develop/tools/additional-tools/vscode/creating-certificates.html)

### APIs and behaviour

- [Web API overview](https://developer.samsung.com/smarttv/develop/api-references/web-api-references.html)
- [Tizen TV Web Device APIs](https://developer.samsung.com/smarttv/develop/api-references/tizen-web-device-api-references.html)
- [Samsung Product APIs](https://developer.samsung.com/smarttv/develop/api-references/samsung-product-api-references.html)
- [TVInputDevice API](https://developer.samsung.com/smarttv/develop/api-references/tizen-web-device-api-references/tvinputdevice-api.html)
- [Application API](https://developer.samsung.com/smarttv/develop/api-references/tizen-web-device-api-references/application-api.html)
- [ProductInfo API](https://developer.samsung.com/smarttv/develop/api-references/samsung-product-api-references/productinfo-api.html)
- [Network API](https://developer.samsung.com/smarttv/develop/api-references/samsung-product-api-references/network-api.html)
- [TvInfo API](https://developer.samsung.com/smarttv/develop/api-references/samsung-product-api-references/tvinfo-api.html)
- [AppCommon API](https://developer.samsung.com/smarttv/develop/api-references/samsung-product-api-references/appcommon-api.html)
- [SystemInfo API](https://developer.samsung.com/smarttv/develop/api-references/tizen-web-device-api-references/systeminfo-api.html)
- [Getting device capabilities using SystemInfo API](https://developer.samsung.com/smarttv/develop/api-references/tizen-web-device-api-references/systeminfo-api/getting-device-capabilities-using-systeminfo-api.html)
- [TVWindow API](https://developer.samsung.com/smarttv/develop/api-references/tizen-web-device-api-references/tvwindow-api.html)
- [AVPlay API](https://developer.samsung.com/smarttv/develop/api-references/samsung-product-api-references/avplay-api.html)
- [Remote-control guide](https://developer.samsung.com/smarttv/develop/guides/user-interaction/remote-control.html)
- [Terminating applications](https://developer.samsung.com/smarttv/develop/guides/fundamentals/terminating-applications.html)
- [Setting screensaver](https://developer.samsung.com/smarttv/develop/guides/fundamentals/setting-screensaver.html)
- [Retrieving platform information](https://developer.samsung.com/smarttv/develop/guides/fundamentals/retrieving-platform-information.html)
- [Checking network status](https://developer.samsung.com/smarttv/develop/guides/fundamentals/checking-network-status.html)

## Questions requiring customer, Samsung, or integrator confirmation

The target-device table answers what the model *ships with*. These are the gaps
it does not close.

- What is the full model code and sales-region suffix for the actual TV? The
  spec sheet cited above is the Singapore `HG85U800FAWXXS`; another region's
  suffix can change tuner, DRM, and hospitality behaviour.
- Which firmware and Tizen version does the device report? Tizen 9.0 is inferred
  from the 2025 lineup, not documented for HTV.
- Which HU8000F screen size is being installed? The app canvas is 1920×1080 on
  all of them, so this affects mounting and viewing distance, not layout.
- LYNK Cloud is supported by the model but sold separately — has the property
  actually licensed and activated it, or is another management platform in use?
- How are `.wgt` packages distributed? LYNK Cloud, TEP, or USB Cloning are all
  present on this model; only one will be the agreed path.
- "Power On Mode" exists on this model, but can it target a custom `.wgt`, and
  who configures it — the Hospitality Menu, TEP, or the integrator?
- What exact action returns the guest to the configured IPTV service?
- Is IPTV multicast or unicast, and what protocol, codec, VLAN, and DHCP
  configuration does it use? The model supports Samsung LYNK DRM — confirm
  whether the headend uses it, since that rules AVPlay in or out.
- Are the TVs daisy-chained through Ethernet Bridge (LAN-Out)? This affects
  per-device addressing and token provisioning.
- Is Security Mode enabled, and will it block Developer Mode or `.wgt` installs?
- Which TEP or partner privileges will Samsung authorize for this project?
- May any guest name be displayed, and what clearing SLA is required?
