# Kestrel fork: Firefox mirror

This is a mirror of Mozilla's Firefox tree, kept for the per-task scheduling hint
Kestrel adds to the browser.

- `kestrel/hint` carries the Kestrel-owned copy of the patch, whose payload is
  `dom/ipc/kestrel/KestrelHint.h`: a header-only helper that sets the hint
  (`sched_setattr(2)`, `SCHED_FLAG_KESTREL_HINT` = `1ULL << 40`) and fails
  harmlessly on a stock kernel, called from the content process where the
  foreground/background decision already exists.
- The patch applied against the browser Kestrel actually builds from is carried
  by [`kestrel-distro/zen-browser`](https://github.com/kestrel-distro/zen-browser)
  as `kestrel/firefox-kestrel-hint.patch`, generated against the Firefox tag
  that overlay pins, with an apply check in CI.

The payload's `scripts/check-kestrel-abi.py` checks the patch's constants against
`linux-kestrel`, so the two cannot drift.

Nothing else in this mirror is Kestrel's: `main` and the release branches track
Mozilla exactly, and no browser code of Kestrel's own is merged here. To refresh
the hint branch, rebase it onto the Firefox tag the browser build pins.

Upstream Firefox README follows.

---

![Firefox Browser](./docs/readme/readme-banner.svg)

[Firefox](https://firefox.com/) is a fast, reliable and private web browser from the non-profit [Mozilla organization](https://mozilla.org/).

### Contributing

To learn how to contribute to Firefox read the [Firefox Contributors' Quick Reference document](https://firefox-source-docs.mozilla.org/contributing/contribution_quickref.html).

We use [bugzilla.mozilla.org](https://bugzilla.mozilla.org/) as our issue tracker, please file bugs there.

### Resources

* [Firefox Source Docs](https://firefox-source-docs.mozilla.org/) is our primary documentation repository
* Nightly development builds can be downloaded from [Firefox Nightly page](https://www.mozilla.org/firefox/channel/desktop/#nightly)

If you have a question about developing Firefox, and can't find the solution
on [Firefox Source Docs](https://firefox-source-docs.mozilla.org/), you can try asking your question on Matrix at
chat.mozilla.org in the [Introduction channel](https://chat.mozilla.org/#/room/#introduction:mozilla.org).
