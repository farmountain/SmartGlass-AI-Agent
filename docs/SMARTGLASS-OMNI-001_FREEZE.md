# SMARTGLASS-OMNI-001 — Ray-Ban Gen 2 Integration Freeze

**Status:** ASSESSMENT FROZEN — IMPLEMENTATION NOT YET AUTHORIZED  
**Date:** 2026-12-31  
**Repository:** `farmountain/SmartGlass-AI-Agent`  
**Baseline branch:** `main`  
**Baseline commit inspected:** `ef57c2e27272612948433708a2eb65ba5d2b8558`  
**Freeze branch:** `spec/smartglass-omni-001-freeze-20261231`

## 1. Objective

Integrate Ray-Ban Meta Wayfarer Gen 2 as the wearable sensor and voice interface for a user-controlled, vendor-independent assistant. The Android phone is the wearable edge gateway; a 32GB desktop is the primary local inference and agent-control node.

This document freezes the target configuration, architectural boundaries, repository-preservation rules, verification gates, and implementation sequence. It does not claim that physical hardware integration, DAT API compatibility, real-time audio, or MiniCPM-o 5.5 inference has already passed.

## 2. Frozen configuration

| Dimension | Decision |
|---|---|
| Glasses | Ray-Ban Meta Wayfarer Gen 2 |
| Phone | OPPO Reno 12 Pro |
| Phone OS baseline | Android / ColorOS; record exact installed build before testing |
| Desktop | 32GB RAM; record CPU, OS, storage, and network before benchmarking |
| Topology | Android + desktop on a trusted local network |
| Glasses access | Official Meta Wearables Device Access Toolkit (DAT) for Android |
| Primary inference host | Desktop |
| Production inference boundary | `llama.modchip` is the intended common inference backend |
| Multimodal model candidate | MiniCPM-o 5.5, experimental pending runtime compatibility and resource tests |
| Cognitive memory | HipCortex |
| Orchestration | AAO |
| Execution/control plane | ADF |
| Independent verification | AVP / UGQM |
| Default data retention | Raw audio, raw frames, and transcripts are not retained unless explicitly enabled |
| Cloud | Not required for the core local path; any cloud offload must be explicit and policy-controlled |

The phone is not the default host for the 35B total-parameter MiniCPM-o model. The 32GB desktop is a test host, not proof that a given quantization, runtime, or real-time workload will fit or perform adequately.

## 3. Repository evidence and current assessment

The repository was inspected before preparing this freeze. Relevant existing modules and findings:

| Existing path / module | Evidence-based assessment | Preservation decision |
|---|---|---|
| `sdk-android/.../rayban/MetaRayBanManager.kt` | Public facade exists; current DAT adapter is incomplete and contains mock fallbacks | Preserve public API; replace internals only after SDK/API verification |
| `MetaRayBanManager.SdkFacade` | Provides a useful seam between real and mock device implementations | Preserve interface where possible |
| `MockSdkFacade` | Emits synthetic frames/audio and placeholder photos | Preserve for deterministic tests; make mock mode explicit |
| `DatSdkFacade` | Registration waits only a fixed delay; does not observe confirmed registration; camera permission flow is TODO; audio path explicitly falls back to mock; video/photo failures can fall back to mock | Treat as non-production; no successful hardware status may be inferred from fallback |
| `SmartGlassEdgeClient.kt` | Existing HTTP client supports session creation, audio chunks, JPEG frames, multimodal queries, and session closure | Reuse; extend only if a measured transport gap requires it |
| `DatSmartGlassController` and its tests | State-machine and controller tests use injected mock facade | Preserve; add physical-device tests separately |
| `sdk-android/build.gradle.kts` | Current file declares no actual DAT SDK artifact dependency; comments describe application-ID-only integration | Correct against the current official SDK distribution; do not copy old repository snippets blindly |
| `sdk-android/src/main/AndroidManifest.xml` | DAT application ID is hard-coded; analytics opt-out is currently false; several permissions are declared | Move environment-specific configuration out of source; review permissions and analytics policy |
| `docs/meta_dat_implementation_plan.md` and hardware guides | Useful historical plan/runbook, but some SDK, app and hardware assumptions are stale | Retain as history; add this freeze rather than silently rewriting history |

### 3.1 Critical current defects to resolve

1. **False-positive connection risk:** `connect()` can return after starting registration and a delay without observing a confirmed registered/connected state.
2. **Silent mock substitution:** camera/photo/audio errors can fall back to mock output. This makes an apparently successful demo invalid as physical-device evidence.
3. **Audio is not implemented in the current DAT facade:** the current method explicitly returns mock audio.
4. **Reflection fragility:** method/field names and constructors are discovered reflectively. This is not an adequate production contract for a versioned SDK.
5. **Dependency drift:** repository documentation references older DAT coordinates and GitHub Packages, while current official Android SDK documentation describes Maven Central artifacts. Reconcile against the official release actually selected.
6. **Privacy configuration:** analytics opt-out is false in the current manifest and must be an explicit reviewed choice. The hard-coded application ID must be verified against the Wearables Developer Center registration.
7. **Documentation drift:** README claims and historical integration documents overstate completion relative to the current implementation inspected.

## 4. Target architecture

```text
Ray-Ban Meta Wayfarer Gen 2
  camera / microphone / speaker / device inputs
                 |
                 | Official Meta DAT
                 v
OPPO Reno 12 Pro — Android Edge Gateway
  - DAT lifecycle, permissions, capability discovery
  - explicit REAL vs MOCK device mode
  - timestamped audio/video event capture
  - bounded queues, backpressure, cancellation
  - local consent and privacy controls
                 |
                 | trusted local Wi-Fi / LAN
                 | existing SmartGlass edge protocol first
                 v
32GB Desktop — Local AI & Control Node
  - SmartGlass edge runtime / session API
  - model adapter boundary
  - llama.modchip production inference path
  - MiniCPM-o 5.5 compatibility experiment only
  - HipCortex contextual memory
  - AAO objective/orchestration
  - ADF controlled execution
  - AVP / UGQM independent verification
                 |
                 | response / permitted audio output
                 v
Android gateway -> DAT audio output -> Ray-Ban speakers
```

### 4.1 Responsibility boundaries

- **DAT adapter:** only device registration, permissions, capability discovery, camera/audio/input APIs, and lifecycle.
- **Android edge runtime:** timestamping, bounded buffering, downsampling, transport, user consent, visible connection state, and recovery.
- **Desktop inference:** multimodal inference and response generation. No assumption that MiniCPM-o is supported by `llama.modchip`.
- **HipCortex:** contextual state and memory; not a second orchestrator.
- **AAO:** objective hierarchy, policy-constrained planning and agent coordination.
- **ADF:** execution/control plane. It does not receive implicit permission to act merely because the glasses captured a command.
- **AVP / UGQM:** independent checks of authorization, execution evidence, outcome, and receipt.

### 4.2 Data and trust boundaries

- The phone-to-desktop path should use a trusted local network and authenticated transport. Plain HTTP is acceptable only for isolated development tests; production acceptance requires authenticated encrypted transport.
- Do not expose the desktop edge API directly to the public internet.
- Raw media is transient by default. Any persistence requires explicit user opt-in, purpose, retention period, and deletion path.
- No continuous recording or background capture without an explicit, visible user-controlled session.
- Treat speech recognition and visual interpretation as untrusted input. Require explicit authorization for consequential actions.
- Every action request carries an authorization decision and correlation/session ID. The verifier must not trust the model's self-reported success.

## 5. Official platform constraints to verify

Meta's current Wearables Device Access Toolkit documentation states that DAT supports Android and Ray-Ban Meta Gen 1 and Gen 2, with capability availability varying by device. DAT 1.0 is described as the stable release rolling out from 30 September 2026. Full toolkit capabilities are subject to supported-country availability and developer enrollment.

Before coding against an API:
1. Confirm Singapore account/region eligibility and the current supported-country list in the Wearables Developer Center.
2. Confirm Gen 2 firmware and Meta AI companion-app version.
3. Register the actual Android application ID and release channel; verify that the physical glasses have the integration available.
4. Use the current official Android SDK/API reference and its release notes. Do not assume old reflective signatures or old 0.2.x dependencies remain valid.
5. Pin the selected DAT version and its transitive dependencies after a clean Android build.

The OPPO Reno 12 Pro official specifications list 12GB RAM configurations and Bluetooth 5.4. Exact regional SKU, installed ColorOS/Android build, available memory, and background execution restrictions must be recorded on the actual handset. The phone is the sensor gateway, not the 35B model host.

## 6. Verification-first implementation plan

No phase is considered complete from a mock-only test. Each gate produces reproducible logs, test outputs, and a signed-off evidence record.

### Gate 0 — Baseline, access and environment freeze

**Work**
- Record repository commit and clean working-tree status.
- Record OPPO model/SKU, Android and ColorOS build, RAM/storage configuration, battery state, and power settings.
- Record desktop CPU, OS, RAM, network interface, and available storage.
- Confirm Ray-Ban Gen 2 firmware, Meta AI app version, DAT developer account, country eligibility, application ID and tester/release-channel registration.
- Select official DAT SDK release and confirm artifact coordinates/API reference.

**Pass evidence**
- Environment manifest and SDK version manifest committed as documentation.
- Developer portal registration and region eligibility confirmed.
- No unresolved prerequisite that blocks physical-device session creation.

**Fail / stop**
- If Singapore access or Gen 2 capability is unavailable, stop physical integration work and report the blocker. Do not substitute mock success.

### Gate 1 — Preserve baseline and prove existing seams

**Work**
- Run existing Android unit tests and backend tests before edits.
- Build current Android modules and record warnings/failures.
- Exercise `SdkFacade` injection and `SmartGlassEdgeClient` against a local test server.
- Add or confirm a machine-readable mode indicator: `MOCK` or `REAL_DAT`.
- Make REAL mode fail closed if DAT is missing, registration is unconfirmed, permission is denied, or streaming is unavailable.

**Pass evidence**
- Baseline test report and build report.
- Mock tests remain deterministic.
- REAL mode cannot emit placeholder media or silently fall back to mock.
- Existing public facade and client APIs remain backward-compatible unless a documented versioned change is approved.

### Gate 2 — DAT registration and physical device lifecycle

**Work**
- Replace reflection-based guesses with the official typed SDK APIs.
- Implement registration, state observation, capability discovery, permission handling, connect/disconnect and cancellation.
- Handle unpaired, out-of-range, low-battery, permission-denied, app-not-registered, and firmware/app-version mismatch states.
- Record DAT lifecycle events without storing media.

**Pass evidence**
- Physical Gen 2 is identified by DAT.
- Registered/connected state is observed from the SDK, not inferred from a delay.
- 20 consecutive connect/disconnect cycles complete without leaked sessions or false-connected states.
- Negative cases produce explicit errors and never activate mock output in REAL mode.

### Gate 3 — Physical camera and photo capture

**Work**
- Implement the current SDK camera stream/photo APIs.
- Validate frame format, dimensions, timestamps, ordering, dropped frames and session closure.
- Introduce bounded frame queue and backpressure; begin with a configurable 5 fps AI sampling target while preserving source timestamps.
- Keep raw frame persistence disabled.

**Pass evidence**
- At least 100 consecutive frames are proven to originate from the physical glasses, with monotonic sequence/timestamp evidence.
- Photo capture returns decodable physical-device media.
- Disconnect or permission revocation stops capture and closes resources.
- Test artifacts distinguish physical frame hashes/metadata from mock fixtures.

### Gate 4 — Audio capture and speaker playback

**Work**
- Implement current DAT speech/microphone and audio output APIs using official supported capabilities.
- Verify format, sample rate, channels, chunk timing, timestamps and playback routing.
- Validate duplex limitations and whether simultaneous capture/playback is supported for the exact Gen 2 + phone + SDK combination.
- Add cancellation, interruption and audio-focus handling.

**Pass evidence**
- A physical spoken phrase produces non-empty device-originated audio/transcription evidence.
- A generated response is audibly played through the glasses speakers, not the phone speaker, when the SDK/device exposes that capability.
- Start/stop and interruption behavior is repeatable.
- No mock audio is accepted as REAL-mode evidence.

### Gate 5 — Phone-to-desktop streaming and multimodal response

**Work**
- Reuse `SmartGlassEdgeClient` and the existing session/frame/audio/query endpoints first.
- Run the desktop edge service on the trusted LAN; configure the phone endpoint explicitly.
- Add authenticated encrypted transport before production use.
- Add event IDs, source timestamps, queue limits, backpressure, reconnect and replay protection.
- Validate audio/video alignment and bounded memory use.

**Pass evidence**
- Physical frame and audio events are correlated to one session and reach the desktop.
- Desktop returns a response tied to the originating session/event IDs.
- Network loss and recovery do not duplicate actions or corrupt session state.
- Measure end-to-end latency (median, P95, P99), throughput, frame loss, queue depth, phone/desktop memory, CPU, network and battery; report distributions rather than a single best-case result.

### Gate 6 — Model compatibility and resource evaluation

**Work**
- Test the production `llama.modchip` path independently of the DAT integration.
- Evaluate MiniCPM-o 5.5 as an optional candidate only after confirming supported model format, operators/kernels, MoE routing, audio/video interfaces and runtime backend compatibility.
- Record quantization, model artifact hash, context length, cache policy, peak RSS, CPU utilization, thermal behavior and token/audio/video latency.
- Compare a simpler supported multimodal baseline if MiniCPM-o cannot run through the required backend.

**Pass evidence**
- Reproducible load/inference report on the 32GB desktop.
- No claim that 3B active parameters means only 3B parameters need to reside in memory.
- No claim of real-time performance without sustained end-to-end measurement.
- Model choice does not change the device adapter, memory authority, orchestration, or verifier boundaries.

### Gate 7 — Authorized assistant actions and independent verification

**Work**
- Connect responses to HipCortex/AAO/ADF through existing documented interfaces.
- Introduce explicit intent confirmation for actions with external effects.
- Use least-privilege credentials and scoped tools.
- Produce an execution record, independent verification result and receipt for every action.
- Test prompt injection via speech, signs, screens, and ambient audio; visual/audio content is data, never authority.

**Pass evidence**
- Unauthorized actions are rejected before execution.
- Approved actions have traceable authorization, input evidence, execution record and independent outcome verification.
- A model-generated “success” without external evidence is classified as unverified.
- Disconnect, cancellation and stale-session conditions cannot trigger delayed actions.

### Gate 8 — Full-duplex soak, recovery and release decision

**Work**
- Run continuous observation while responses and background tasks are active.
- Test barge-in, cancellation, reconnect, app background/foreground, phone lock, network change and desktop restart.
- Run a 30-minute controlled soak with metrics collection.
- Review privacy, battery, thermal and data-retention behavior.

**Pass evidence**
- No silent switch to mock, no unauthorized action, no unbounded queue growth, no orphaned session, and no raw-media persistence against policy.
- All observed errors are surfaced and recoverable or fail closed.
- A release decision is made from the complete evidence pack, not from a demo.

## 7. Frozen acceptance principles

These are hard invariants, not performance claims:

1. **REAL means physical:** every REAL-mode camera/audio claim must be traceable to a DAT device-originated event.
2. **No silent fallback:** REAL mode must fail closed; mock mode is explicitly labelled.
3. **No false connection:** connected state requires observed DAT registration/session state.
4. **No implicit authority:** observation or transcription never authorizes an action.
5. **Independent verification:** outcomes are verified outside the model's own assertion.
6. **Bounded resources:** queues, buffers, retries and session lifetimes have explicit limits.
7. **Privacy by default:** raw audio/video/transcripts are not retained unless explicitly opted in.
8. **Model independence:** MiniCPM-o is replaceable; `llama.modchip` remains the intended production backend boundary.
9. **Repository continuity:** existing modules and tests are extended in place; no parallel replacement architecture.
10. **Evidence before GO:** each gate requires logs, test results, environment versions and a reviewer decision.

Performance thresholds (latency, frame rate beyond the initial sampling configuration, battery drain, memory ceiling and task success) are to be baselined on the actual OPPO + Gen 2 + desktop combination before freezing numerical release targets. Do not import stale targets from historical documents without measurement.

## 8. Repository change policy

- This freeze adds a new assessment document only.
- Do not rewrite `MetaRayBanManager`, `SmartGlassEdgeClient`, `DatSmartGlassController`, backend APIs, or model adapters as part of the freeze.
- Keep `MockSdkFacade` and current mock tests for deterministic development, but enforce explicit mode separation.
- Implementation changes should be split into small, reviewable commits and gated by the phase evidence above.
- Any change to the frozen device, deployment topology, production inference backend, privacy defaults, or authorization boundary requires a documented decision update.

## 9. Official references

- Meta DAT overview: https://developers.meta.com/wearables/device-access-toolkit/
- Meta DAT FAQ (supported devices, stable 1.0 rollout, country and OS constraints): https://developers.meta.com/wearables/faq/
- Official Android SDK repository: https://github.com/meta/meta-wearables-dat-android
- OPPO Reno12 Pro Singapore specifications: https://www.oppo.com/sg/smartphones/series-reno/reno12-pro/specs/
- SmartGlass-AI-Agent: https://github.com/farmountain/SmartGlass-AI-Agent

---

**Freeze conclusion:** Configuration and verification plan are frozen. Repository evidence shows a reusable facade and edge client, but the current DAT adapter is not yet production-ready: registration confirmation, permission flow, audio capture, typed SDK integration, and fail-closed REAL mode remain implementation work. No physical Gen 2 integration or MiniCPM-o real-time performance is claimed as passed.
