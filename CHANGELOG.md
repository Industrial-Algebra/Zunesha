# Changelog

All notable changes to Zunesha are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **`INDEX_BUFFER` in the created-buffer usage set.** Zunesha buffers
  now carry `VK_BUFFER_USAGE_INDEX_BUFFER_BIT` alongside storage/vertex/
  transfer (usage is immutable at creation, so the flag rides every
  buffer). Goldenweek's indexed drawing binds Zunesha buffers as index
  buffers; without the flag every such bind is
  VUID-vkCmdBindIndexBuffer-buffer-08784-invalid — layer-visible even on
  drivers that present leniently. Regression test records an index bind
  into a graphics-family command buffer (the gate harness asserts layer
  cleanliness).
### Added — Metal buffer provenance

- **`MetalDevice::owns_buffer`** — the Metal mirror of 0.3's
  `VulkanDevice::owns_buffer`: drop-function discriminant via `fn_addr_eq`
  + creating-`MTLDevice` pointer identity. Closes the opaque-handle trust
  boundary for Goldenweek-Metal's `import_zunesha_buffer`: a buffer from a
  *different* `MTLDevice` (multi-GPU Macs) is rejected by consumers before it
  is bound into this device's encoders (Metal resources are per-device).
  Same-GPU `MetalDevice` instances share the per-GPU `MTLDevice` singleton
  and therefore both answer `true` — documented as the correct answer (the
  resources are the same device's), with a test pinning it.

### Fixed — docs

- `cargo doc --all-features -D warnings` was broken on macOS: the
  `with_dispatch` docs linked `crate::vulkan::VulkanDevice::with_compute_queue`,
  which does not exist on that target. The link is now conditional on the
  Vulkan backend being compiled (surfaced by the Metal provenance work —
  the doc job runs on Linux, which never saw it).
## [0.3.0] — 2026-11-25

### Added — buffer provenance

- **`VulkanDevice::owns_buffer`** — reports whether a `Buffer` was created
  by this device (drop-function discriminant via `fn_addr_eq` + logical
  device handle comparison). Closes the opaque-handle trust boundary that
  Goldenweek's M3 `import_zunesha_buffer` documented: a buffer adopted
  from another `VulkanDevice` would otherwise reach
  `vkCmdBindVertexBuffers` and violate VUID common-parent. Non-Vulkan
  boxes report not-owned rather than mis-unboxing (the discriminant fires
  first); with target-exclusive backends the cross-backend case is not
  constructible in a binary.

## [0.2.0] — 2026-10-19

### Added — dispatch-scope guard (ADR 0005 Phase 1)

- **`Device::with_dispatch`** — the consumer dispatch-scope guard: run a
  submission (and its settle) inside the scope and `in_flight()` /
  `is_quiescent()` / `prove_quiescent()` account for it on both backends.
  Implemented on the `GpuEpochTracker`'s new panic-safe `scope`; nesting
  counts depth; unwind retires the epoch.
- **`with_compute_queue` (Vulkan) is now a tracked scope** — entering the
  raw-queue hatch begins an epoch, exit retires it; consumers do not
  nest it inside `with_dispatch`.
- On Vulkan the scope joins the `SubmissionProtocol` (a quiesce cannot
  interleave between epoch-begin and submit); on Metal it is pure epoch
  accounting (documented thread-safe queue, ADR 0004 §4).
- ADR 0005 records Borsalino's teardown constraint as normative —
  epoch-gated quiesce, never blanket `device_wait_idle` — and designs
  cross-queue ownership transfer (per-buffer ledger + release/acquire
  barriers) as Phase 2: **designed, not landed**, per ADR 0001's
  reversibility clause.
- **Breaking (0.x):** `with_dispatch` is a required `Device` trait
  method; `NoDeviceStub` implements it as the identity. No external
  implementors exist today.
- **`ZUNESHA_REQUIRE_VULKAN` CI gate** (r1 P2): the Linux vulkan jobs now
  install an ICD (llvmpipe) and hard-fail on device-init failure —
  previously every Vulkan test silently skipped on ubuntu-latest (no ICD
  installed), so green never proved execution. Mirrors
  `ZUNESHA_REQUIRE_METAL`. Capability-degradation reporting (successful
  init, missing optional queue) still reports rather than fails; the
  gate helper is regression-tested (`skip_no_device_gate_is_sound`, r2
  P1 — its first cut recursed).

## [0.1.2] — 2026-10-10

### Fixed — allocation-failure cleanup (2026-10-10)

Found by the Borsalino Phase-2 review (PR #60 round 1): the buffer
creation paths leaked partial state on allocation failure. Every failure
step now frees what was created before it propagates:

- `buffer_new` (device-local branch): staging-allocation failure frees
  the device buffer+memory; upload-transfer failure frees both
  allocations **only when nothing reached the GPU** and propagates the
  original transfer error (r1: the detail was initially discarded).
  After a successful submit with a failed wait, the GPU's access to the
  buffers is indeterminate — that case deliberately leaks rather than
  destroy in-flight resources (r2 P1), and sets a device-level
  `unconfirmed_submission` flag (r3 P1s) that every destruction path
  now honors: buffer drop and device teardown quiesce best-effort and
  LEAK — with a stderr note — rather than destroy, if the device will
  not quiesce (sound for persistent host-OOM and device loss alike).
  Quiescing is SERIALIZED with submissions through the same lock
  (r4 P1s: a lock-free quiesce could clear a taint a concurrent
  submitter had just set — the lost pending-submission race — and
  overlap `device_wait_idle` with in-flight queue use); the lock and
  flag ship as one shared `TransferProtocol` Arc held by the device
  and every buffer inner.

### Fixed — protocol reentrancy (2026-10-10)

- `with_compute_queue` is reentrant per THREAD (r5 P1 + a pre-existing
  deadlock found by its reproduction): the submit lock provides
  cross-THREAD exclusion only, so nested protocol entry on the holding
  thread — the substrate's own device-local staging transfer during
  `create_buffer`/`create_device_buffer` inside a consumer closure
  (deadlocked since 0.1.1), and a buffer's teardown quiesce when the
  buffer drops at closure end — skips the non-reentrant re-acquisition
  via a thread-local depth marker. Regression:
  `buffer_drop_inside_with_compute_queue_does_not_deadlock`
  (timeout-guarded, RTX 5080).
- Reentrancy is keyed PER PROTOCOL (r6 P1): a thread holding device1's
  protocol must not skip device2's lock on a nested entry — the depth
  is a thread-local map keyed by a unique protocol id, so cross-device
  exclusion survives multi-device processes. Regression:
  `nested_cross_device_entry_still_excludes` (deterministic
  channel-ordered two-device test, RTX 5080; failed against the
  thread-global marker).
- `allocate_buffer`: memory-type lookup, `vkAllocateMemory`,
  `vkBindBufferMemory`, and `vkMapMemory` failures destroy the buffer
  (and free the memory once allocated).
- `allocate_device_local_buffer`: same for memory-type lookup,
  `vkAllocateMemory`, and `vkBindBufferMemory`.

Closed in this patch (was r1 P3): `one_shot_transfer` frees its
command buffer on every pre-submit failure path and documents why the
pending command buffer must NOT be freed after a failed wait.

Runtime fault injection is not feasible in a unit test (ash exposes no
mock layer and a test-only allocator seam is out of patch scope); the
cleanup is verified by construction and code review, matching the
discipline Borsalino adopted for the same shapes.

### Added — Metal backend (ADR 0004)

- **`metal` feature** (macOS, `dep:objc`): `MetalDevice` implementing
  `Device` — ADR-0004 queue reinterpretation (the owned MTLCommandQueue
  services compute + graphics; transfer `None`), `MTLCopyAllDevices`
  device-hint matching, Shared and Private + staging storage modes,
  `create_device_buffer` mandatory override (forces Private regardless of
  strategy), escape hatches (`raw_device`, `raw_buffer`, `command_queue`),
  pools on every objc-minting path, and `ZUNESHA_REQUIRE_METAL` CI
  semantics. Verified on Apple M5 Max (18 Metal tests; 35-test suite green under `ZUNESHA_REQUIRE_METAL=1`).
- **macOS CI** — self-hosted `test-macos` job (hantaro fleet recipe) with
  `ZUNESHA_REQUIRE_METAL=1`.
- **Examples** — `device-info-metal`, `buffer-roundtrip-metal` (with
  non-macOS fallback builds).

### Fixed — Metal backend review round 1 (2026-10-10)

- Typed readback over Metal `contents()` mappings was UB for over-aligned
  `Pod` types — replaced by an aligned byte-copy (`collect_aligned`).
- Per-device readback locking was bypassable by second `MetalDevice`
  instances sharing the MTLDevice singleton — synchronization moved into
  per-buffer state, and genuinely foreign-device reads are rejected.
- Allocation arithmetic could panic (debug) or wrap (release) on overflow —
  now checked, erroring `BufferCreationFailed` in every profile.
- `--features metal --all-targets` now compiles on Linux (example bodies
  gated with a fallback `main`).
- Known follow-up: the Vulkan backend carries the same readback-cast and
  overflow patterns structurally — separate fix, tracked for its own PR.

## [0.1.1] — 2026-10-10

### Fixed — review round 2 (2026-10-10)

- `read_buffer` holds the submission lock through **both** the
  device→staging transfer and the host copy of the shared per-buffer
  staging mapping — previously a concurrent read of the same buffer
  could rewrite the mapping mid-copy.

### Fixed — review round 1 (2026-10-09)

- **P1 (soundness):** `VulkanDevice: Send + Sync` made the unsynchronized
  staging paths reachable from safe code via cloned `Arc`s — the compute
  queue and transfer command pool are externally synchronized Vulkan
  objects. All submissions are now serialized through a `submit_lock`:
  internally for the substrate's staging transfers, and for consumers via
  the new `VulkanDevice::with_compute_queue` accessor (the protocol
  consumers must join to submit on the shared queue). Regression:
  `concurrent_buffer_creation_is_serialized` (4 threads × create+read).
- Teardown: the blanket `device_wait_idle` in `Drop` is now gated on the
  epoch tracker (a no-op today until consumer dispatch accounting is
  wired; activates exactly when work is outstanding) — removes the
  parallel-teardown driver-lock stampede regressed from Borsalino's prior
  discipline (review finding on both repos).

### Added

- `Queue` and `VulkanDevice` are `Send + Sync`, with the soundness
  contract documented on the type: safe sharing is backed by the
  `with_compute_queue` submission protocol (see below), not an appeal
  to caller discipline.
- `VulkanDevice` now overrides `create_device_buffer` /
  `create_device_buffer_uninit` to **force device-local + staging
  allocation regardless of the negotiated strategy** — a consumer that
  forces `MemoryStrategy::Unified` on discrete hardware still gets
  VRAM-resident data for GPU-resident weights. Found by the Borsalino
  migration survey: the trait documented device-local placement but the
  inherited default delegated to the strategy-respecting `create_buffer`
  (Borsalino's own implementation diverges from its trait docs the other
  way — host-visible under forced `Unified`; this override implements the
  documented contract instead). The trait docs now state the override
  contract and the `create_buffer`-vs-`create_device_buffer` behavioral
  distinction. Behavior-preserving refactor:
  `create_buffer`/`create_buffer_uninit` delegate to a shared
  `buffer_new` path (also removes their internal duplication). Pinned by
  `device_buffer_forces_device_local_under_unified_strategy` (discrete-GPU
  test, verified on RTX 5080).

## [0.1.0] — 2026-10-03

### Fixed — review findings, round 3 (2026-10-03)

- README Design bullets aligned with the current-vs-planned wording:
  Goldenweek wraps `zunesha::Buffer` today, Borsalino not yet;
  unified GC safety labeled the intended guarantee with the pending
  consumer-wiring caveat (device counter alone ≠ compaction evidence).

### Fixed — review findings, round 2 (2026-10-01)

- Compaction call removed from current-release examples: the README
  and book quick starts now demonstrate the protocol with an
  explicitly controlled pure-tracker example (`GpuEpochTracker`
  begin/end/is_quiescent) and state outright that
  `device.is_quiescent()` must not drive compaction today. The
  architecture chapter's tracker claims (source and book copy)
  downgraded to the designed-to-be guarantee with the v0.1
  accounting caveat.
- Goldenweek restored as the **live** consumer (borrows
  `zunesha::VulkanDevice`, wraps `zunesha::Buffer`s — verified against
  Goldenweek develop); Borsalino remains the pending migration. The
  "examples/tests only" assertion is gone; buffer-ownership prose now
  says Goldenweek wraps today, Borsalino not yet. README ecosystem
  table matches.
- Architecture source's remaining `../src/lib.rs` link fixed at the
  source this time (the first fix edited the book copy only and a
  re-carry reintroduced it); rendered-link walk zero on both books.

### Fixed — review findings (2026-10-01)

- Book no longer recommends GC compaction on the device counter: the
  epoch chapter, introduction, and quick start now carry the v0.1
  accounting status (no production dispatch path increments the
  tracker yet) and describe the intended guarantee separately.
- ADRs included as chapters in SUMMARY.md — the Decision Records
  index/queue/architecture links now render to real pages; the
  architecture page's `../src/lib.rs` link replaced with docs.rs.
- Backends table corrected: **Vulkan ships in v0.1** (book and README);
  Metal remains post-v0.1. Ecosystem tables now frame consumer
  migrations (Borsalino/Goldenweek/Baedeker) as planned, not shipped.
- Rendered local-link check added to the verification pass (zero
  missing targets).

### Added
- mdBook documentation (IA Navy theme) — `book/` with Introduction,
  Getting Started, Concepts (device substrate, capability queues, epoch
  tracking), Guide, API overview, Design (architecture, refusals, ADR
  index, critique, roadmap), and example walkthroughs. Netlify deploy
  config (`netlify.toml`) and a `v*`-tag docs workflow; README badge.


### Added — Device Abstraction
- **`Device` trait** — the shared GPU device substrate beneath both
  Borsalino (compute) and Goldenweek (graphics): enumerate devices, resolve
  queues, create/copy/read/write buffers, query limits.
- **Opaque-handle isolation** — `Buffer`, `Queue` expose no backend types.
  Consumers stay FFI-free.
- **`InitRequest`** — named backend, optional `device_hint` (substring match
  against device names) for deterministic device pinning in tests.
- **`NoDevice`** — stub backend for trait-only consumers.

### Added — Capability-Driven Queues (ADR 0002)
- Queue families resolved by capability, not index: dedicated
  compute-without-graphics preferred for compute (async isolation),
  `graphics`/`transfer` queues are `Option` — present only when distinct
  families exist. Never graphics-required: compute-only hardware
  (GB10-class) boots the compute path.
- `prefer_graphics` request enables graphics-readiness (WSI extensions)
  without making it a hard requirement.

### Added — Memory Management
- **`MemoryStrategy`** — `HostVisible` (direct map) or `DeviceLocal`
  (staging + `one_shot_transfer`); detected default per device.

### Added — GPU Epoch Tracker
- `GpuEpochTracker` ported from Borsalino: in-flight dispatch counting and
  quiescence queries for GC coordination (Baedeker).

### Added — Raw-Handle Seams (ADR 0001 / ADR 0003)
- Trusted-consumer accessors on the concrete `VulkanDevice`:
  `raw_instance`, `raw_device`, `physical_device`, `memory_properties`,
  `entry`, and `raw_buffer(&Buffer)` — the zero-copy compute→render interop
  seam Goldenweek's renderer consumes.

### Added — Placement Observability
- **`MemoryPlacement`** (`HostVisible` / `DeviceLocal`) and
  `Device::buffer_placement()` — the *effective* placement of a device's
  buffers, distinct from the requested `MemoryStrategy`. `Auto` resolves at
  init; this reports the resolution so consumers and tests no longer have to
  re-derive the hardware heuristic (per RABBIT_HOLE_2026-09-02).
- **`ZUNESHA_TEST_DEVICE`** test-pinning convention, mirroring Goldenweek's
  `GOLDENWEEK_TEST_DEVICE`.

### Added — Release Polish (v0.1.0)
- **Examples** (`examples/`): `quiescence` (epoch tracker + proof — pure
  CPU, CI-safe), `device-info` and `buffer-roundtrip` (vulkan-gated,
  skip gracefully without a device).
- **`release.yml`** — tag-triggered crates.io publish (version-verified) +
  GitHub Release with changelog-extracted notes.
- **README** — crates.io/docs.rs badges, Examples section, docs.rs link.
- **`docs/ROADMAP.md`** + **`docs/critique.md`** — v0.1.0 snapshot (honest
  weaknesses: tracker vacuity, unowned cross-queue time, single consumer,
  `verify` unproven, single backend).
- **Quiescence-proof TOCTOU honesty** — `QuiescenceProof` docs now state
  the proof certifies a **past** instant (time-of-check/time-of-use window
  between proof and use; consumer discipline closes it). Found by the
  2026-09-29 Borsalino research dive; documented on the type, the tracker
  method, and in the critique before first publish.

### Added — Vulkan Backend (`vulkan` feature)
- Full device/queue/memory/buffer implementation via `ash`: policy-A queue
  resolution, host-visible and device-local buffer paths (verified on
  RTX 5080), graphics-ready WSI extension negotiation
  (`VK_KHR_surface`/`VK_KHR_swapchain`/platform/`VK_EXT_headless_surface`,
  queried and intersected).
