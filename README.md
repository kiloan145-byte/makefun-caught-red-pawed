# Caught Red-Pawed: The Turkey Replacement

[![make.fun bounty](https://make.fun/badge/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d.svg)](https://make.fun/bounty/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d)
[![rank](https://make.fun/badge/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d/kiloan145-byte/makefun-caught-red-pawed/rank.svg)](https://make.fun/bounty/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d)
[![reward](https://make.fun/badge/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d/kiloan145-byte/makefun-caught-red-pawed/reward.svg)](https://make.fun/bounty/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d)

Entry for the [make.fun](https://make.fun/bounty/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d)
bounty "Caught Red-Pawed: The Guilty Dog Christmas Picture Contest": one
square picture of a dog caught red-handed beside a ruined Christmas dinner,
trying to look innocent.

Rebuild angle — one big gag, readable at thumbnail size: the chubby golden
retriever ate the whole Christmas turkey and is now pretending to *be* the
replacement turkey. It lies on its back on a giant silver platter in the
middle of the table, round belly up like a roast, four paws curled in the
air, a sprig of rosemary and big cranberries arranged on its belly as
garnish. Cranberry sauce smears its muzzle and front paws — literally
caught red-pawed — while its huge sideways guilty eyes and frozen
fake-innocent grin insist it was not me. A plain deep-red wall, one wreath,
two empty plates, an overturned gravy boat, a toppled glass and red paw
prints tell the ruined-dinner story with no clutter competing for the laugh.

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
writes a 1024x1024 JPEG of exactly 230,057 bytes.

## License

MIT — see [LICENSE](LICENSE).
