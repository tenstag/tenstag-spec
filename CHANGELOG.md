# Changes

## 0.1.0

The first numbered release. The documents are those the implementations have followed since 2026-11-26 (tenstag
0.12.0, tenstag-python 0.4.0), with one rule worded more plainly:

- LST-024 says outright that tenstag never works out what kind of model a file is: not from its name, not by reading
  it, not by choosing between two matches. Implementations give facts, and programs decide. No behaviour changes.

The specification covers the fingerprint `tfp1`, tags and the tag store, the fingerprint cache, the configuration
file, the built-in locations, the listing of each location, names, and the layouts of ten other programs' model
stores, with test vectors for each.
