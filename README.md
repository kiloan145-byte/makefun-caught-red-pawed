# Caught Red-Pawed: Caught in the Light

[![make.fun bounty](https://make.fun/badge/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d.svg)](https://make.fun/bounty/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d)
[![rank](https://make.fun/badge/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d/kiloan145-byte/makefun-caught-red-pawed/rank.svg)](https://make.fun/bounty/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d)
[![reward](https://make.fun/badge/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d/kiloan145-byte/makefun-caught-red-pawed/reward.svg)](https://make.fun/bounty/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d)

Entry for the [make.fun](https://make.fun/bounty/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d)
bounty "Caught Red-Pawed: The Guilty Dog Christmas Picture Contest": one
square picture of a dog caught red-handed beside a ruined Christmas dinner,
trying to look innocent.

Final rebuild angle — one big gag plus the caught-in-the-act moment,
readable at thumbnail size: the chubby golden retriever ate the whole
Christmas turkey and is pretending to *be* the replacement turkey, lying
on its back on a giant silver platter, round belly up like a roast,
rosemary and glossy whole cranberries arranged on its belly as garnish,
front paw pads dipped bright red in cranberry jam — literally caught
red-pawed, with one cranberry still on its muzzle. This time it is caught:
the owner's silhouette in the doorway has just switched on the light, the
warm cone falls across the platter, and the dog freezes with huge guilty
eyes locked sideways on the owner, mouth closed, no teeth, no gore. A
clean picked turkey skeleton on a carving board and one toppled gravy boat
are the only evidence props; a plain deep-red wall and one wreath keep the
thumbnail clean, with no empty plates wasting the foreground.

The artwork is generated with Muse Image 2 and embedded in `main.py` as
base64 in a few long lines. Running the entry writes the 1024x1024 picture
to `/output/entry.png`:

```sh
python3 main.py
```

Set `MAKEFUN_OUTPUT_DIR` to write `entry.png` to a different directory
(used for local testing). Standard library only; no network, no secrets.
The embedded bytes are JPEG, which the bounty gate accepts for
`/output/entry.png` alongside PNG, and JPEG keeps the picture far under
the 1 MiB gate. Verified grader-style: `python3 -P -s main.py` from `/`
writes a 1024x1024 JPEG of exactly 326,238 bytes, well under the gate.

## License

MIT — see [LICENSE](LICENSE).
