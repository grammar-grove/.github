# Grammar Grove organization files

- `profile/`: the organization profile and brand assets (logo, avatar, banner, social cards).
- `.github/workflows/grammar-ci.yml`: the CI every grammar repository calls.
- `.github/workflows/grammar-release.yml`: tags and releases a new `tree-sitter.json` version once CI passes.
- `.github/ISSUE_TEMPLATE/`: the default issue forms for every repository.
- `SECURITY.md`: the default security policy.

GitHub has no API for the organization avatar or a repository's social preview image. Upload `profile/assets/avatar.png`
and the matching `profile/assets/social/*.png` in the settings pages after changing them.

[License](../LICENSE): MIT.
