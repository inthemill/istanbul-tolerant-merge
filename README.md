[![Build Status](https://travis-ci.org/inthemill/istanbul-tolerant-merge.svg?branch=master)](https://travis-ci.org/inthemill/istanbul-tolerant-merge)

# istanbul-tolerant-merge
Merges several istanbul coverage report JSON files into one. Additional to the built in merging capability of `istanbul report` istanbul-tolerant-merge has the following features:

- it normalizes absolute path to relative ones. This helps when you want to create html-output
- fixes a problem with karma-coverage-istanbul-reporter where statment ids start with 0 instead of 1
- Aligns list of statements, if they do not match exactly

## Installation

With [npm](https://www.npmjs.com/) do

    npm install istanbul-tolerant-merge --save-dev

## Publishing

The `publish.yml` GitHub Actions workflow uses npm 12 and publishes a patch
release when a commit is pushed to `master`. It tests the package and increments
the latest version published to npm. The version is changed only in the workflow:
`package.json` and `package-lock.json` on `master` use the development placeholder
`0.0.0-snapshot`. After publishing, the workflow tags the source commit with the
published version (for example, `v1.2.7`). It needs permission to push tags, but
does not push a commit to `master`.

Configure a trusted publisher in the package's npm settings for GitHub Actions:

- Organization or user: `inthemill`
- Repository: `istanbul-tolerant-merge`
- Workflow filename: `publish.yml`
- Environment: leave empty
- Allowed actions: enable direct publishing (`npm publish`)

No npm publishing token is needed. A new trusted publisher must complete its
first successful publish within two days. See the [npm trusted publishing
documentation](https://docs.npmjs.com/trusted-publishers).

Publishes are serialized, with at most 100 runs waiting. If a run fails, check
the Actions log and npm registry before rerunning it. A rerun calculates its
version from the latest published version. When the latest npm package records
its Git commit, the workflow rejects a commit that is already published or
older, to avoid replacing newer code with an older release.
If npm publishing succeeds but pushing the tag fails, create and push the
missing version tag manually on the source commit shown in the Actions run.

## Usage

```bash
npx istanbul-tolerant-merge --out coverage/coverage.json "coverage/partial/*.json"
```

## Help

```
Usage: istanbul-tolerant-merge.js --out path/to/output.json "a/**.json"
b/input.json

Options:
  --out      output path for merged raw coverage report JSON file
                                                             [string] [required]
  --base     if pathes in coverage report JSON files are absolute, they will be
             rewritten relative based to this value
      [string] [default is current working directory]
  --help     Show help                                                 [boolean]
  --version  Show version number                                       [boolean]

at least one path to raw coverage report JSON files is required
```
