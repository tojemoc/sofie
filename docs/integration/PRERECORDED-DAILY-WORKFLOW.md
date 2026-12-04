# Správy 360s — prerecorded daily workflow and source of truth

Správy 360s is a 360-second news show, prerecorded in one take Monday–Friday,
17:30–18:30. The vMix program recording (including audio) is the final publishable
output: there is no further postproduction in the normal workflow.

## Source-of-truth order

1. **NAS / media share** is the source of truth for media files and their real
   durations. Rundown Editor probes clip length with `ffprobe`; Sofie blueprints use
   that probed length so non-looping clips freeze on their last frame instead of
   cutting to black.
2. **unopus (Rundown Editor)** is the source of truth for everything editorial and
   structural: rundown order, segment/part contents, scripts, timing intent, graphics
   payloads, and AUTO-take intent.
3. **Sofie** must adhere exactly to the unopus rundown and configuration. It is not a
   second editorial truth and must not silently reinterpret the rundown.
4. **vMix and CasparCG** are execution/reporting devices. They must put everything on
   screen and report failures back through Sofie; they do not decide editorial state.

Because of this order, an "AUTO mismatched" state is not useful operator information:
a mismatch should be impossible. unopus exports the intended `autoNext` state directly;
Sofie executes it.

## AUTO take contract

- **SYN** is the only part type with an operator-toggleable AUTO mode.
- **Intro** and **Outro** are always AUTO when active.
- **ILU, DoubleBox, SJV, Šport, and Weather are never AUTO takes.** SJV and Šport may
  look like SYN visually, but operationally they are ILU-style reads: the presenter
  reads voice-over over them and the next take is manual.
- Skipped or floated parts never export AUTO.

## Daily folder contract

Each broadcast day has a date-named media folder:

```text
clips/<yy-mm-dd>/
```

A rundown generated for a day looks into that day's folder. CasparCG must see the same
media tree (directly, synced, or symlinked). The final vMix recording for that show is
also stored in the same daily folder, beside the clips used for the recording.

Older exports or NAS copies may still have flat paths such as `clips/HEADLINE1.mov`.
That flat layout is legacy, not the current contract. To migrate a show, create its
`clips/<yy-mm-dd>/` folder, move only that show's editorial clips and final vMix
recording there, and update the Rundown Editor `fileName` / `iluFile` values to include
the date folder. Shared non-editorial media stays flat: `loops/`, `wipes/`, and
`assets/` are not date-scoped.

## Implemented automation

Rundown Editor already implements the daily clone mechanism:

- a template rundown is selected in settings;
- at the configured time in `Europe/Bratislava` (or the configured IANA timezone), the
  backend clones the template for the new broadcast day;
- generation is idempotent through the `dailyGenerations` table, so scheduler ticks,
  restarts, and manual generation cannot duplicate the same day;
- copied rundowns retime `expectedStartTime` / `expectedEndTime` to the target date;
- media listing resolves the rundown's broadcast day to `clips/<yy-mm-dd>`.

Implementation details live in unopus (`backend/src/background/dailyTemplateScheduler.ts`,
`backend/src/background/api/dailyGeneration.ts`, and `backend/src/background/media.ts`).

## Target editor workflow

1. On Monday morning, the editors find a fresh rundown cloned from the show template.
2. They fill in prompter text, graphics text/timing, and choose media from that day's
   `clips/<yy-mm-dd>` folder.
3. The show is recorded once, start to finish, in vMix.
4. The final recording is written to the same daily folder.
5. The next workday receives a fresh clone pointing at the new date folder. Repeat
   through Friday.

## Future re-take stitching workflow

The desired future refinement is segment-level re-takes without destructive editing:

1. vMix records the whole show continuously.
2. When the operator jumps back and sets a segment as next for a re-take, Sofie marks
   the logical segment boundary and the corresponding position in the whole-show
   recording.
3. The final export stitches the best take of each segment: the bad portion is replaced
   by the later successful segment recording, without manual postproduction.
4. `gfx/logo-counter` becomes the logical show clock rather than a simple wall-clock counter; Sofie sends exact elapsed-second CG UPDATEs at the milestones.
   It represents seconds elapsed from the logical beginning of the show, so it can be
   paused, rewound, or set to a timestamp when the operator breaks linear flow and redoes
   a take.

This stitching behavior is a target design, not the currently implemented workflow.
