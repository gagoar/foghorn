<!-- test fixture: synthetic text for the checker, not a real release -->
## v1.2.3 (2025-01-01)

* Add a dry-run mode ([#12](https://example.invalid/acme/tool/issues/12))

    The tool can now print what it would change:

    ```sh
    $ tool --dry-run
    would remove build/old.js
    ```

* Rename an internal helper ([#13](https://example.invalid/acme/tool/issues/13))

    This change has no visible output.
