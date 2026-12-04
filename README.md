# Wraith Warden: WRAITH for Kiro Crew

![The Kiro Crew inside the WRAITH mansion](docs/img/wr_95.jpg)

<p><img src="docs/img/wr_3.jpg" width="49%"> <img src="docs/img/wr_20.jpg" width="49%"></p>

The Wraith Warden as a Kiro Crew app. It is part of [WRAITH](https://github.com/kosesena/wraith), which
proves, requirement by requirement, that a Kiro spec's tests really guard it: it plants small bugs
(mutants) in the code and traces every one that slips past the tests back to the requirement it breaks.

**Live mansion:** https://wraith-mansion.vercel.app

- **Agent** `wraith-warden`: runs WRAITH on a Kiro project, explains the verdicts, hands haunted
  requirements to the Bug Hunter. It never decides a verdict itself.
- **Skill** `wraith`: the commands, the three verdicts, how to read a survivor, and how to treat an
  equivalent mutant.
- **Cron** `warden-nightly-scan` (03:00 Europe/Istanbul): a script cron, `warden.py:scan`, with no
  model call. It runs `wraith scan` and `wraith gate` in the project named in its message and keeps
  `live/warden.json` and `live/verdicts.json` for the haunted mansion, which shows the Warden at work
  while it scans and lights the house with the new verdicts.

```bash
git clone https://github.com/kosesena/wraith-warden
kirocrew app install "$(pwd)/wraith-warden"
kirocrew app enable wraith        # trust it first: App Store, or Settings, Security, Third-party apps
```

Edit the cron's message to point `project` at your Kiro project and `live` at `mansion/live`.

The scan needs WRAITH in the project (`npx wraith scan`): see the
[WRAITH README](https://github.com/kosesena/wraith#readme) for the CLI, the gate and the Kiro skeleton.

Built for Kiroween 2026. MIT licensed.
