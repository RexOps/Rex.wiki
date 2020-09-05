## Preparation

1. Prepare the release notes for the website
    - base it on the changelog, following previous release notes as template
    - push it to the website repo, open a PR, and wait for CI/human feedback with the release note
    - prepare a news post too, following previous release posts as template

## Default release process

1. Release with `dzil release`
    - use a fourth number in the version, and add `--trial` for trial releases: `V=1.10.0.1 dzil release --trial`
1. Commit all generated changes with the commit message (`Release 1.10.0`)
1. Tag the release commit with the version (`git tag 1.10.0`)

## [Alternative] Build and upload method

1. Tag the release commit with the version (`git tag 1.10.0`)
1. Build the release with `dzil build`
    - use a fourth number in the version, and add `--trial` for trial releases: `V=1.10.0.1 dzil build --trial`
1. Check the build contents as needed
1. When satisfied, upload tarball to PAUSE

## Wrap up release

1. Push the tag to master branch
1. Publish the release notes to the website
1. Announce new release on the various channels
    - mailing list
    - IRC
    - twitter
    - reddit
    - facebook