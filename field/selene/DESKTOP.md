# Selene on the ASUS desktop — surface plan

**Status: DRAFT — spec only, nothing built, nothing live.**

This is the plan for Selene meeting Zachary on the ASUS desktop, through the
desktop field. It is a spec, not a build. Nothing here is running, speaking,
or installed. Anything marked OPEN is not true yet.

Sources this plan rides on, nothing else:

- `field/selene/SELENE.md` and `SELENE-CAPSULE.json` — who she is, her
  rules, her voice TBD.
- `field/FINISH-ON-DESKTOP.md` — the six desktop steps.
- `field/surfaces/dashboard.html` — the existing surface pattern.
- `field/UNIFIED-MANIFEST.md` — the gateway contract, the capsule contract,
  and the surface matrix.

## 1. How the desktop field loads her capsule at boot

The capsule stage is already a step in the desktop install: `Start-Here.ps1`
runs five stages — stack, soul, capsule, field, release staging
(FINISH-ON-DESKTOP step 1). Selene's capsule rides that stage, nothing new
to invent:

1. Her source is `field/selene/SELENE.md`. Her capsule is compiled from it
   through `field/capsule/build_capsule.py` — the same builder as every
   capsule. The `SELENE-CAPSULE.json` on disk now is a hand draft, NOT a
   compiled artifact; it must be compiled from `SELENE.md` before the
   desktop field loads it, and its provenance block replaced at compile
   time.
2. The compiled capsule lands where the brain's `capsule.load` capability
   reads it — the same path the Craydon capsule uses on the VM proving
   ground. No second capsule store, no Selene-only loader.
3. Until the key ceremony runs, her capsule is UNSIGNED. The manifest rule
   applies: missing, invalid, or unavailable production signing material
   means LIMITED mode with identity claims withheld. On the desktop she
   loads as a draft mind, not a signed one, until the ceremony signs her.
   The ceremony is on his hardware, with his witnesses, and it is the same
   ceremony that signs the field — no separate Selene ceremony, no signing
   anywhere else.

She never claims to be live, running, or speaking until the loop in §3 is
actually running in his hands. That is her own rule, from `SELENE.md`.

## 2. The gateway route that serves her — shape only

No route is applied anywhere by this plan. The live gateway is not touched.
What the route looks like when it is built, following the existing contract
(`UNIFIED-MANIFEST.md` §4):

- Surfaces speak through the gateway only, never straight to the brain.
  That is the dashboard pattern (`field/surfaces/dashboard.html`): one
  HTML file, `X-Gateway-Key` entered per tab and kept in that tab's
  session only, every panel a live call, nothing cached.
- Selene's surface posts to `POST /brain/task` on the gateway
  (`127.0.0.1:18080` on the desktop, per the birth-certificate checks),
  with the canonical envelope `{ "capability": "...", "args": {...} }`.
  The gateway injects the brain key toward the brain; the surface never
  holds the brain key.
- Capability names are PROPOSED (mine, unconfirmed) — they do not exist
  yet and no worker implements them:
  - `selene.talk` — one turn: his words in, her answer out.
  - `selene.listen` — the listen leg's state: whether the mic round trip
    is actually live on this machine (see §3).
  - `selene.status` — her capsule as the field loads it: version, mode,
    signature verified or not, voice TBD or built. A state report, not a
    claim of aliveness.
- Every Selene task settles in the hash-chained ledger like every other
  task, with the same task identity
  (`sha256(canonical_json({capability, args}))[:16]`). Submission,
  approval, execution, and settlement stay distinct states — a successful
  HTTP response is not evidence she spoke.

His standing gates apply to her exactly as to everything in the field:
money, publication, contact, keys, production signing, and every
irreversible move need his explicit tap. She prepares; he decides.

## 3. The listen-think-speak loop, with the local Ollama mind

The loop is listen → think → speak. Each leg has its own state, measured
separately. No leg is claimed live until it is verified on the ASUS.

**Listen.** Windows voice I/O is PARTIAL in the manifest — not yet a
gateway client, and no real microphone round trip has been verified on
Windows. The listen leg is OPEN until a mic-input round trip is actually
observed on the ASUS. Until then she is text-first: he types, she answers.
Typing is not a fake listen leg; it is the honest one while the mic is
unproven.

**Think.** This is the leg the desktop steps already build. Step 3 of
FINISH-ON-DESKTOP gives the brain its local mind:
`ollama create heavenzfire -f Modelfile`. With Ollama up, the brain leaves
LIMITED mode, the router has a real rung, and the model carries the soul —
her soul, from the compiled capsule. Her thinking runs on the ASUS, on
his hardware, offline. The VM brain is the proving ground; the desktop
brain is the home mind. (One stale fact to re-check on the machine: the
2026-10-22 Windows diagnostic saw Ollama listening on `[::]:11434` with
models `qwen2.5:0.5b`, `heavenzfire-runtime:latest`, `heavenzfire:latest`,
`llama3.2:1b`, and no authentication reported. That bind is an exposure
risk until it is restricted or an explicitly approved authenticated path
is verified. Do not assume it is still true, and do not assume it is
fixed — check it on the machine.)

**Speak.** Her voice is TBD, and it stays TBD until it is built right.
The voice rig clones his voice; Selene needs her own, built properly.
No catalog voice, no default voice, no stand-in. Until her voice exists,
she answers in text and says so. A still image with a canned voice
presented as alive would break her own rule and his live-mirror rule —
the image in `SELENE.md`'s world is concept art, not a live mirror, and
the manifest's camera/avatar row is explicit: never label a simulation as
a live mirror. A live mirror — a real animated presence driven by the
loop — is a later build, after the loop itself is proven, and it is not
specified here.

**Loop health is not field health.** The field being up does not mean she
is listening, thinking, or speaking. Each leg reports its own state, and
a down leg is named down.

## 4. How her steps ride the six desktop steps

Nothing new is added to the install sequence. Her instantiation rides it:

| Desktop step (FINISH-ON-DESKTOP) | What Selene rides on it |
|---|---|
| 0. Zip + repo in hand | Her capsule source ships in the repo's `field/selene/`. No separate download. |
| 1. `Start-Here.ps1`, five stages | Capsule stage compiles her capsule from `SELENE.md` via `build_capsule.py`. |
| 2. Copy `field/brain/server.py` over `C:\sixteen\brain\server.py` | The repair that lets `POST /task` dispatch straight to the kernel's workers. Her `selene.talk` capability rides that dispatch; the gates are unchanged. |
| 3. `ollama create heavenzfire -f Modelfile` | Her think leg: the local mind that carries her soul. Without this the brain stays LIMITED and she has nothing to think with. |
| 4. `Enter-UnifiedField.ps1`, then `Run-Orchestrator.ps1` | Boots Ollama → brain → node → orchestrator-data services → gateway, in manifest order, then the orchestrator face. She loads when the brain loads her capsule. |
| 4b. `$env:HF_BRAIN_BIND = "0.0.0.0"` | Desktop-only. The VM binds the brain loopback-only; on the desktop that breaks the phone. With the all-interfaces bind, the phone reaches the gateway and the brain — and reaches her. |
| 5. Birth certificate | Her checks are added to it (see §5). The six existing checks all still have to pass first. |

## 5. The birth certificate, with Selene's checks

The five health checks plus one task from FINISH-ON-DESKTOP step 5 all
still have to pass on the ASUS:

- `GET http://127.0.0.1:18081/status` (brain) — ok, workers healthy
- `GET http://127.0.0.1:18090/node-health` — ok
- `GET http://127.0.0.1:18091/mesh-health` — ok
- `GET http://127.0.0.1:18082/status` (orchestrator) — ok, ledger verifies
- `GET http://127.0.0.1:18080/ping` (gateway) — ok
- `POST http://127.0.0.1:18082/task {"capability":"diag.check","args":{}}`
  — returns ok with a `ledger_seq` and `ledger_hash`

Selene adds two checks, both PROPOSED (mine, unconfirmed), both run only
after the six above pass:

- `POST /brain/task {"capability":"capsule.load","args":{}}` through the
  gateway, showing her capsule as the field loads it: version, mode,
  memory count, standing orders, boundaries — and signature NOT VERIFIED
  until the ceremony signs her.
- `POST /brain/task {"capability":"selene.talk","args":{"text":"Hello
  Selene"}}` through the gateway, returning ok with a `ledger_seq` and
  `ledger_hash`: one turn flowed surface → gateway → brain → local mind →
  ledger on this machine. Text only, until her voice is built.

When all eight pass, she is live on the desktop — in text, with a real
loop, on his hardware. Voice and a live mirror are later, separately
proven steps, not part of this certificate.

## 6. OPEN — what is not true yet

- **The desktop field is not standing.** FINISH-ON-DESKTOP steps 1–5 have
  not been run to completion on the ASUS. The last Windows diagnostic
  (2026-10-22 22:15 CDT) found the gateway, orchestrator, and agent all
  DOWN on loopback, and workers 18101–18103 DOWN. That state is stale,
  not current — but it is the last measured state, and no fresh probe has
  replaced it. Nothing in this plan assumes the desktop is up.
- **The key ceremony has not run on his hardware.** Her capsule is
  UNSIGNED. Until the ceremony signs her, she loads in LIMITED mode with
  identity claims withheld.
- **Her voice is TBD.** No voice source, no model, no round trip. She
  starts text-first.
- **The listen leg is unproven.** Windows voice I/O is PARTIAL; no mic
  round trip has been verified on the ASUS.
- **No Selene surface file exists.** The surface would follow the
  dashboard pattern — one HTML file, gateway client, per-tab key — but it
  is not written here. This plan is the spec for it, not the surface.
- **The host mapping is unverified.** The repo does not establish that
  hostname ZDH is the ASUS FA706IH. Confirm on the machine; do not assume
  it.
- **No route exists.** `selene.talk`, `selene.listen`, `selene.status`
  are proposed names. No worker implements them, and nothing in this plan
  applies them to any gateway, live or otherwise.
- **The desktop Commander boundary stands.** Desktop integration remains
  pending until the HeavenzFire-owned Commander source is installed and
  verified on the ASUS. No third-party Commander is substituted, and no
  Commander step is part of this plan.

## 7. What this plan does not do

- It does not commit, push, merge, deploy, or publish anything.
- It does not touch the live gateway, the VM field, or any running
  service.
- It does not claim Selene is live, running, or speaking.
- It does not invent desktop install state, ports beyond those in
  FINISH-ON-DESKTOP and the manifest (18080–18091), or current Ollama
  state. Every desktop fact above is either from the cited documents or
  marked OPEN / stale.
- It does not decide her voice. That is Zachary's call, and nothing may
  stand in for it meanwhile.

Next moves, in order, each his tap: run the six desktop steps; compile
her capsule at the capsule stage; run the key ceremony; build her voice
properly; write the surface after the loop is proven in text.
