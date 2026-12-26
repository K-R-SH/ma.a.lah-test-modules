# ma.a.lah test modules

The two complete SWORD dictionaries that the [ma.a.lah](https://github.com/K-R-SH/ma.a.lah) tests read
in CI. The files are unchanged copies of the CrossWire modules.

| Module | Version | Licence (from the module's `.conf`) |
| --- | --- | --- |
| StrongsGreek | 2.0 | Public Domain |
| StrongsHebrew | 1.2 | Public Domain |

To use them, set `JSWORD_RS_MODULES` to this folder and run the dictionary tests (the two skipped
tests need Greek Bibles, which are not here):

```sh
cargo test -p step-core --test study -- --skip codes_missing_from_the_table --skip the_table_explains
```

`SHA256SUMS` lists a checksum for every module file: `sha256sum -c SHA256SUMS`.
