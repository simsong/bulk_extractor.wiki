# Testing

Current testing guidance is maintained with the source:

* [Contributor test and fixture guidance](https://github.com/simsong/bulk_extractor/blob/main/CONTRIBUTING.md)
* [Test-only controls](https://github.com/simsong/bulk_extractor/blob/main/doc/testing.md)
* [Legacy regression-driver documentation](https://github.com/simsong/bulk_extractor/blob/main/tests/README.md)

Run validation through the Makefile. For normal source changes use `make
check`; use `make distcheck` when build or distribution files change. The
scanner lists and test matrix formerly on this page describe version 1-era
behavior and are not current guidance.
