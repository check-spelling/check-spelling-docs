Each event should be listed in the [**Action Log**](https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows/using-workflow-run-logs#viewing-logs-to-diagnose-failures).

- [unrecognized-spelling](#unrecognized-spelling)
  - [Resolution](#unrecognized-spelling-r)
- [unrecognized-spelling-commit-message](#unrecognized-spelling-commit-message)
  - [Resolution](#unrecognized-spelling-commit-message-r)
- [unrecognized-spelling-pr-description](#unrecognized-spelling-pr-description)
  - [Resolution](#unrecognized-spelling-pr-description-r)
- [unrecognized-spelling-pr-title](#unrecognized-spelling-pr-title)
  - [Resolution](#unrecognized-spelling-pr-title-r)
- [noisy-file](#noisy-file)
  - [Resolution](#noisy-file-r)
- [bad-regex](#bad-regex)
  - [Resolution](#bad-regex-r)
- [no-newline-at-eof](#no-newline-at-eof)
  - [Resolution](#no-newline-at-eof-r)
- [non-alpha-in-dictionary](#non-alpha-in-dictionary)
  - [Resolution](#non-alpha-in-dictionary-r)
- [whitespace-in-dictionary](#whitespace-in-dictionary)
  - [Resolution](#whitespace-in-dictionary-r)
- [unexpected-line-ending](#unexpected-line-ending)
  - [Resolution](#unexpected-line-ending-r)
- [mixed-line-endings](#mixed-line-endings)
  - [Resolution](#mixed-line-endings-r)
- [duplicate-pattern](#duplicate-pattern)
  - [Resolution](#duplicate-pattern-r)
- [forbidden-pattern](#forbidden-pattern)
  - [Resolution](#forbidden-pattern-r)
- [deprecated-feature](#deprecated-feature)
  - [Resolution](#deprecated-feature-r)
- [large-file](#large-file)
  - [Resolution](#large-file-r)
- [file-not-available](#file-not-available)
  - [Resolution](#file-not-available-r)
- [limited-references](#limited-references)
  - [Resolution](#limited-references-r)
- [check-dictionary-not-found](#check-dictionary-not-found)
  - [Resolution](#check-dictionary-not-found-r)
- [extra-dictionary-not-found](#extra-dictionary-not-found)
- [fallback-dictionary-not-found](#fallback-dictionary-not-found)
- [dictionary-not-found](#dictionary-not-found)
  - [503 (internal server error)](#503-internal-server-error)
    - [Resolution](#503-internal-server-error-r)
  - [429 (too-many-requests)](#429-too-many-requests)
    - [Resolution](#429-too-many-requests-r)
  - [404 (file not found)](#404-file-not-found)
    - [Resolution](#404-file-not-found-r)
      - [If the url exists](#if-the-url-exists)
      - [Auto-detect](#auto-detect)
      - [Update](#update)
      - [Use older dictionaries](#use-older-dictionaries)
      - [Use multiple prefixes](#use-multiple-prefixes)
- [bad-dictionary-source-prefixes](#bad-dictionary-source-prefixes)
  - [Resolution](#bad-dictionary-source-prefixes-r)
- [candidate-pattern](#candidate-pattern)
  - [Resolution](#candidate-pattern-r)
  - [candidate-pattern with check_file_names file with use_sarif](#candidate-pattern-with-check_file_names-file-with-use_sarif)
    - [Suggestions for candidate pattern matching paths-of-checked-files.txt](#suggestions-for-candidate-pattern-matching-paths-of-checked-filestxt)
- [unsupported-repo-notation](#unsupported-repo-notation)
- [unsupported-configuration](#unsupported-configuration)
  - [`only_check_changed_files` and `use_sarif`](#only_check_changed_files-and-use_sarif)
  - [`use_sarif` and `security-events: write`](#use-sarif-and-security-events-write)
    - [Resolution](#use-sarif-and-security-events-write-r)
  - [`use_sarif` and private repositories](#use-sarif-and-private-repositories)
    - [Resolution](#use-sarif-and-private-repositories-r)
  - [`use_sarif` and `act`](#use-sarif-and-act)
  - [`check_extra_dictionaries` in `pr-trusted-keys` of `load-config-from`](#check-extra-dictionaries-in-pr-trusted-keys-load-config-from)
    - [Resolution](#check-extra-dictionaries-in-pr-trusted-keys-load-config-from-r)
- [unsupported-configuration-event](#unsupported-configuration-event)
  - [Resolution](#unsupported-configuration-event-r)
- [unsupported-task](#unsupported-task)
  - [Resolution](#unsupported-task-r)
- [minified-file](#minified-file)
  - [Resolution](#minified-file-r)
- [duplicate-extra-dictionary](#duplicate-extra-dictionary)
  - [Resolution](#duplicate-extra-dictionary-r)
- [required-download-failed](#required-download-failed)
  - [Resolution](#required-download-failed-r)
    - [Examples](#examples)
- [check-file-path](#check-file-path)
  - [Identifying the problematic items](#identifying-the-problematic-items)
  - [Resolution](#identifying-the-problematic-items-r)
- [token-is-substring](#token-is-substring)
  - [Resolution](#token-is-substring-r)
- [summary-table-skipped](#summary-table-skipped)
  - [Resolution](#summary-table-skipped-r)
- [summary-tables-error](#summary-tables-error)
  - [Resolution](#summary-tables-error-r)
- [slow-file](#slow-file)
  - [Resolution](#slow-file-r)
- [slow-file-list](#slow-file-list)
  - [Resolution](#slow-file-list-r)
- [ignored-expect-variant](#ignored-expect-variant)
  - [Resolution](#ignored-expect-variant-r)
- [update-expect-variant](#update-expect-variant)
  - [Resolution](#update-expect-variant-r)
- [no-files-to-check](#no-files-to-check)
  - [Resolution](#no-files-to-check-r)
- [noisy-file-list](#noisy-file-list)
  - [Resolution](#noisy-file-list-r)
- [noisy-commit-message](#noisy-commit-message)
  - [Resolution](#noisy-commit-message-r)
- [noisy-pr-title](#noisy-pr-title)
  - [Resolution](#noisy-pr-title-r)
- [noisy-pr-description](#noisy-pr-description)
  - [Resolution](#noisy-pr-description-r)
- [empty-file](#empty-file)
- [utf16-surrogate](#utf16-surrogate)
- [utf16-surrogate-file](#utf16-surrogate-file)
  - [Resolution](#utf16-surrogate-file-r)
- [sarif-generation-failed](#sarif-generation-failed)
  - [Resolution](#sarif-generation-failed-r)
- [unclosed-block-ignore](#unclosed-block-ignore)
  - [Resolution](#unclosed-block-ignore-r)
- [unclosed-block-ignore-begin](#unclosed-block-ignore-begin)
  - [Resolution](#unclosed-block-ignore-begin-r)
- [unclosed-block-ignore-end](#unclosed-block-ignore-end)
  - [Resolution](#unclosed-block-ignore-end-r)
- [missing-on-pull-request-event](#missing-on-pull-request-event)
  - [Resolution](#missing-on-pull-request-event-r)
- [missing-merge-head](#missing-merge-head)
  - [Resolution](#missing-merge-head-r)
- [missing-checkout](#missing-checkout)
  - [Resolution](#missing-checkout-r)
- [excludes-generation-failed](#excludes-generation-failed)
  - [Resolution](#excludes-generation-failed-r)
- [binary-file](#binary-file)
  - [Resolution](#binary-file-r)
- [homoglyph-word](#homoglyph-word)
  - [Resolution](#homoglyph-word-r)
- [missing-rule-definition](#missing-rule-definition)
  - [Resolution](#missing-rule-definition-r)
- [single-line-file](#single-line-file)
  - [Resolution](#single-line-file-r)
- [checkout-failed-unknown-cause](#checkout-failed-unknown-cause)
  - [Resolution](#checkout-failed-unknown-cause-r)
- [unused-config-file](#unused-config-file)
  - [Resolution](#unused-config-file-r)
- [no-new-commits-to-check](#no-new-commits-to-check)
  - [Resolution](#no-new-commits-to-check-r)
- [check-for-bug-report](#check-for-bug-report)
  - [Resolution](#check-for-bug-report-r)
- [broken-configuration](#broken-configuration)
  - [Resolution](#broken-configuration-r)
- [empty-github-repository](#empty-github-repository)
  - [Resolution](#empty-github-repository-r)
- [migrate-underscores-to-dashes](#migrate-underscores-to-dashes)
  - [Resolution](#migrate-underscores-to-dashes-r)
- [out-of-bounds-symbolic-link](#out-of-bounds-symbolic-link)
  - [Resolution](#out-of-bounds-symbolic-link-r)
- [unexpected-input-value](#unexpected-input-value)
  - [Resolution](#unexpected-input-value-r)
- [rate-limit-hit](#rate-limit-hit)
  - [Resolution](#rate-limit-hit-r)

ℹ️ As of [v0.0.20](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.20), workflows can [[configure whether specific events are treated as ❌Errors or ⚠️Warnings|Feature: Treat specific errors as warnings]].

# unrecognized-spelling

```
Warning: reffy.js:27:4 ... 17, Warning - `compatilibity` is not a recognized word. (unrecognized-spelling)
Warning: src/browserlib/extract-dfns.mjs:159:11 ... 20, Warning - `hyperlink` is not a recognized word. (unrecognized-spelling)
```

The token isn't in the dictionary

## <a id="unrecognized-spelling-r"></a>Resolution

- If there's a correct word (e.g. `compatibility`), correct the spelling
- If the word should be in the dictionary, add it to `allow.txt`
- If a portion of the line shouldn't be checked, add a pattern to `patterns.txt` -- see [[Configuration Examples: patterns]]
- If it isn't really a word, but you're temporarily using it, add it to `expect.txt`

# unrecognized-spelling-commit-message

```
Error: https://github.com/check-spelling-sandbox/autotest-check-spelling/commit/47aecbdae2b9f31f1b332b24b42e41e7338bcc14#:11:30 ... 37, Error - `oneline` is not a recognized word. (unrecognized-spelling-commit-message)
```

The token found in the commit message isn't in the dictionary

## <a id="unrecognized-spelling-commit-message-r"></a>Resolution

- If there's a correct word (e.g. `one-line`), correct the spelling
- If the word should be in the dictionary, add it to `allow.txt`
- If a portion of the line shouldn't be checked, add a pattern to `patterns.txt` -- see [[Configuration Examples: patterns]]
- If commit messages shouldn't be checked, disable the feature [check_commit_messages](https://github.com/check-spelling/check-spelling/wiki/Configuration#check_commit_messages)

Note that for commit messages and pull requests, `expect.txt` isn't checked.

# unrecognized-spelling-pr-description

```
Error: https://github.com/check-spelling-sandbox/autotest-check-spelling/pull/1#:11:30 ... 37, Error - `oneline` is not a recognized word. (unrecognized-spelling-pr-description)
```

The token found in the pull request description isn't in the dictionary

## <a id="unrecognized-spelling-pr-description-r"></a>Resolution

- If there's a correct word (e.g. `one-line`), correct the spelling
- If the word should be in the dictionary, add it to `allow.txt`
- If a portion of the line shouldn't be checked, add a pattern to `patterns.txt` -- see [[Configuration Examples: patterns]]
- If commit messages shouldn't be checked, disable the feature [check_commit_messages](https://github.com/check-spelling/check-spelling/wiki/Configuration#check_commit_messages)

Note that for commit messages and pull requests, `expect.txt` isn't checked.

# unrecognized-spelling-pr-title

```
Error: https://github.com/check-spelling-sandbox/autotest-check-spelling/pull/1#:1:30 ... 37, Error - `oneline` is not a recognized word. (unrecognized-spelling-pr-title)
```

The token found in the pull request title isn't in the dictionary

## <a id="unrecognized-spelling-pr-title-r"></a>Resolution

- If there's a correct word (e.g. `one-line`), correct the spelling
- If the word should be in the dictionary, add it to `allow.txt`
- If a portion of the line shouldn't be checked, add a pattern to `patterns.txt` -- see [[Configuration Examples: patterns]]
- If commit messages shouldn't be checked, disable the feature [check_commit_messages](https://github.com/check-spelling/check-spelling/wiki/Configuration#check_commit_messages)

Note that for commit messages and pull requests, `expect.txt` isn't checked.

# noisy-file

```
Warning: bridge/client/app/\_models/metadata.ts:1:1 ... 1, Warning - Skipping `bridge/client/app/_models/metadata.ts` because there seems to be more noise (6) than unique words (3) (total: 6 / 7). (noisy-file)
```

This generally means that the file doesn't appear to be English.

Technically it means there are fewer unique dictionary words in the file than unique non-word tokens.

ℹ️ Info: [[Feature: Autodetect noisy files]]

## <a id="noisy-file-r"></a>Resolution

- If the file shouldn't be in the repository, `git rm` it (recently the tool flagged a spurious `.mp4` file)
- If the file shouldn't be checked, add a matching entry to `excludes.txt`
  - there should be a section "Some files were automatically ignored 🙈" which includes sample entries and the location where they should be added
- If the file should be checked, some combination of:
  - add entries to the dictionary (via `allow.txt`)
  - mask runs of noise (via `patterns.txt`)
- If you really just need to check the files, see [[Scan noisy files|Feature: Scan noisy files]]

# bad-regex

```
Warning: .github/actions/spelling/patterns.txt:5:1 ... 9, Warning - bad regex (bad-regex)
```

Perl 5 didn't like the regular expression.

The log should actually provide a more detailed message from Perl.

You can test your pattern with [Regular Expression Test Page for Perl](https://www.regexplanet.com/advanced/perl/).

The tool generally doesn't apply flags that significantly modify evaluation (it might apply `/g`).

## <a id="bad-regex-r"></a>Resolution

* If the pattern is in `patterns.txt`, `candidate.patterns`, or `line_forbidden.patterns`, then correct the pattern. If the pattern was copied from another source, please report the error to that source.
* Otherwise, if the pattern appears to be generated by check-spelling itself, please review [`bad-regex` issues in check-spelling](https://github.com/check-spelling/check-spelling/issues?q=is%3Aissue%20bad-regex) and if you don't find a match, open one.

# no-newline-at-eof

This means that you used a tool that didn't include a newline at the end of your text file.

Unix tools get quite upset and confused by this.

(git) `diff` and `patch` get frustrated and will yield odd jitter markings because of it.

`wc -l` will not treat the last line of your file as a file (an off by one error of sorts).

## <a id="no-newline-at-eof-r"></a>Resolution

`echo >> file`

Or open it in a text editor that will fix it for you (`vi`, `nano`, ...).

# non-alpha-in-dictionary

By default, dictionary entries are composed of 26 letters (`a-z` in both uppercase and lowercase), apostrophe (`'`), and a newline (`\n`). - This can be changed (see [Feature: Configurable word characters](https://github.com/check-spelling/check-spelling/wiki/Feature%3A-Configurable-word-characters)).

Words are generally at [least 3 characters long](https://github.com/check-spelling/check-spelling/wiki/Configuration#shortest_word).

If you include any other characters (including `-`), the entry will be ignored.

This is mostly a matter of pragmatism. If `-` is matched by [`ignore-pattern`](https://github.com/check-spelling/check-spelling/wiki/Configuration#ignore-pattern), you might be worried that the tool doesn't know the color `sea-green`, that's ok, the tool doesn't _see_ `sea-green`, it ignores the `-` and sees the words `sea` and `green`, and unless you remove one or both of those words from its dictionary (using `reject.txt`), it will accept both.

Since it doesn't see `sea-green` as a single word, trying to add `sea-green` to your dictionary won't work.

## <a id="non-alpha-in-dictionary-r"></a>Resolution

- If the item includes a `'` and [`punctuation-pattern`](https://github.com/check-spelling/check-spelling/wiki/Configuration#punctuation-pattern) covers `'`, ensure that your [`ignore-pattern`](https://github.com/check-spelling/check-spelling/wiki/Configuration#ignore-pattern) doesn't match `'`.

- If the word you're trying to put in the dictionary is `pre-emptively`, just replace all instances of it with `preemptively`.

If you want to accept `avii-ridge` in your repository, you can:

- add `avii` to your dictionary (by adding it to `allow.txt`),
- add `\bavii-ridge\b` in `patterns.txt`, or
- add `avii` to `expect.txt`.

# whitespace-in-dictionary

ℹ️ This warning was renamed to `unexpected-line-ending` in [v0.0.20](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.20).

```
Warning: .github/actions/spelling/expect.txt:1:5 ... 6, Warning - entry has unexpected whitespace (whitespace-in-dictionary)
```

This generally means you have a mix of DOS and Unix line endings.

The tool generally assumes it's only going to see Unix line endings.

## <a id="whitespace-in-dictionary-r"></a>Resolution

Use `dos2unix`.

e.g.:

```
dos2unix .github/actions/spelling/expect.txt
```

# unexpected-line-ending

```
Warning: .github/actions/spelling/expect.txt:1:5 ... 6, Warning - entry has unexpected whitespace (whitespace-in-dictionary)
```

This generally means you have a mix of DOS and Unix line endings.

The tool generally assumes it's only going to see Unix line endings.

## <a id="unexpected-line-ending-r"></a>Resolution

Use `dos2unix`.

e.g.:

```
dos2unix .github/actions/spelling/expect.txt
```

# mixed-line-endings

This generally means you have a mix of DOS and Unix line endings.

## <a id="mixed-line-endings-r"></a>Resolution

Use `dos2unix`.

e.g.:

```
dos2unix your-file.txt
```

# duplicate-pattern

```
Warning: .github/actions/spell-check/patterns.txt:201:1 ... 58, Warning - Pattern is the same as pattern on `.github/actions/spell-check/patterns.txt:72` (duplicate-pattern)
```

This is generated when a pattern is defined more than once.

This may be caused by updating/merging an update for a base (e.g. from [check-spelling/spell-check-this](https://github.com/check-spelling/spell-check-this)).

## <a id="duplicate-pattern-r"></a>Resolution

As the check is for strictly identical patterns, you should remove the duplicate patterns.

# forbidden-pattern

```
Warning: unknown-words.sh:894:43 ... 59, Warning - `patterns patterns` matches an objections.patterns entry. (forbidden-pattern)
```

This is generated by [[Forbidden patterns|Feature: Forbidden patterns]].

The repository has a specific regular expression defining a pattern that it doesn't want used.

⚠️ Currently each hit will be logged whereas [unrecognized-spelling](#unrecognized-spelling) will trigger [limited-references](#limited-references). This will probably change, possibly before [v0.0.20](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.20).

## <a id="forbidden-pattern-r"></a>Resolution

Identify the pattern and either rewrite your code not to match it, or adjust the pattern not to match your code.

# deprecated-feature

Over time, features will be deprecated. Typically a replacement will be available.
Eventually support for the deprecated feature will be removed.

## <a id="deprecated-feature-r"></a>Resolution

Please try to migrate to the newer supported item.

# large-file

```
Warning: gigantic-file.sh:0:0 ... 0, Warning - size `10000000` exceeds limit `1000000`. (large-file)
```

This is generated by [[Configurable file size limits|Feature: Configurable file size limits]].

## <a id="large-file-r"></a>Resolution

If you want to check the file, you can adjust the file size limit.

If the file should be skipped, please add it to `excludes.txt`.

# file-not-available

```
Warning: .github/actions/spelling-locales/fa/candidate.patterns:1:1 ... 1, Warning - No such file or directory (file-not-available)
```

This is generated when a configuration file is a symlink that references a nonexistent (or unreadable) file.

## <a id="file-not-available-r"></a>Resolution

- Create the referenced file.
- Replace the symlink.

# limited-references

```
Warning: pkg/testutil/testutil_windows.go:26:67 ... 69, Warning - `amd` is not a recognized word-- found 80 times. (limited-references)
```

This is generated when a word appears more than [[unknown_word_limit|Configuration#unknown_word_limit]] times.

## <a id="limited-references-r"></a>Resolution

If the item is a word, add it to `expect` or `allow`.

If the item should be masked with a pattern, add a matching `pattern`.

If the file(s) containing it shouldn't be checked, add patterns to skip them to `excludes`.

If the item is misspelled, fixing the reported instances will disclose additional instances.
You could of course use your local tools to find the remaining instances.

# check-dictionary-not-found
This is reported when entries in [check_extra_dictionaries](https://github.com/check-spelling/check-spelling/wiki/Configuration#check_extra_dictionaries) are not found. See [dictionary-not-found](#dictionary-not-found).

As of [v0.0.25](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.25), check-spelling should be able to properly test fallback dictionaries and make suggestions based on them.

## <a id="check-dictionary-not-found-r"></a>Resolution

* If you have set `cspell` to something in `dictionary_source_prefixes` but have not set `check_extra_dictionaries` to something based on that value, you'll want to set it to an appropriate value, possibly `check_extra_dictionaries: ""`.
* If you have set `check_extra_dictionaries` to a value, you'll want to make sure that the values it has are compatible with the values of `dictionary_source_prefixes` / map to available resources.

# extra-dictionary-not-found
This is reported when entries in [extra_dictionaries](https://github.com/check-spelling/check-spelling/wiki/Configuration#extra_dictionaries) are not found. See [dictionary-not-found](#dictionary-not-found).

Note that there is no fallback for entries in `extra_dictionaries`.

# fallback-dictionary-not-found
A second attempt is made to resolve [extra_dictionaries](https://github.com/check-spelling/check-spelling/wiki/Configuration#extra_dictionaries), and when they fail this is reported. See [dictionary-not-found](#dictionary-not-found).

# dictionary-not-found

Test the url manually. What to do will depend on the error code from the web server.

## <a id="503-internal-server-error"></a>503 (internal server error)

```
Failed to retrieve cspell:r/src/r.txt (https://raw.githubusercontent.com/check-spelling/cspell-dicts/v20230509/dictionaries/r/src/r.txt)
HTTP/2 503 
server: Varnish
retry-after: 0
```

### <a id="503-internal-server-error-r"></a>Resolution

Rerun the workflow.

check-spelling [v0.0.22](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.22)+ includes code to retry these failures.

## <a id="429-too-many-requests"></a>429 (too many requests)

```
Error: Failed to retrieve cspell:java/src/java-terms.txt -- HTTP 429 for https://raw.githubusercontent.com/check-spelling/cspell-dicts/v20230509/dictionaries/java/src/java-terms.txt (check-dictionary-not-found)
```

### <a id="429-too-many-requests-r"></a>Resolution

For `check-dictionary-not-found`, consider limiting the list of [`check_extra_dictionaries`](https://github.com/check-spelling/check-spelling/wiki/Configuration#check_extra_dictionaries) -- possibly to `""`.

You can also merge `.txt` dictionaries together into a single file and then point to that combined dictionary. You can use a normal `https:` url instead of a `cspell:` url -- the `cspell:` urls are just aliases to paths in `https://raw.githubusercontent.com/`.

## <a id="404-file-not-found"></a>404 (file not found)

```
Error: Failed to retrieve cspell:software-terms/softwareTerms.txt -- https://raw.githubusercontent.com/check-spelling/cspell-dicts/v20220814/dictionaries/software-terms/softwareTerms.txt (dictionary-not-found)
```

This can happen if a path to a dictionary is incorrect.

The most common case is when upgrading versions of check-spelling. Newer versions may use refreshed versions of the [cspell: dictionaries](https://github.com/streetsidesoftware/cspell-dicts) and their dictionaries are reorganized periodically.

Another case that happens is when GitHub is broken.

### <a id="404-file-not-found-r"></a>Resolution

#### If the url exists

If the dictionary should exist, verify it exists by visiting the url in a browser.

File a [ticket against support](https://support.github.com/contact/bug-report).

The logs should include a `x-github-request-id`, possibly a `x-served-by` and an `x-fastly-request-id`. You should probably include all the request headers...

#### Auto-detect

🪄 **Recommended Solution**

You can simply remove the dictionary reference(s) and remove (if present):

```yaml
  with:
    check_extra_dictionaries: ''
```

This will let check-spelling suggest new dictionaries.

#### Update

You can browse through the current dictionaries and identify suitable replacements. The output will show a URL which includes a repository and tag (e.g. `check-spelling/cspell-dicts/v20220814`), you can thus browse to https://github.com/check-spelling/cspell-dicts/tree/v20220814/dictionaries/. That might be something like (although you should consider which dictionary/dictionaries are relevant to your repository):

```yaml
  with:
    extra_dictionaries:
      cspell:software-terms/src/network-os.txt
      cspell:software-terms/src/software-tools.txt
      cspell:software-terms/src/network-protocols.txt
```

#### Use older dictionaries

If you want to continue to use the previous dictionaries, you can check the run output of a previous version of check-spelling for the `with:` output, e.g.:

```yaml
  with:
    dictionary_source_prefixes: {"cspell": "https://raw.githubusercontent.com/check-spelling/cspell-dicts/v20220427/dictionaries/"}
```

and specify the single dictionary directly (by expanding any url prefixes, e.g. `cspell:` appropriately), e.g.:

```diff
   with:
     extra_dictionaries:
-      cspell:software-terms/softwareTerms.txt
+      https://raw.githubusercontent.com/check-spelling/cspell-dicts/v20220427/dictionaries/software-terms/softwareTerms.txt
```

You could also copy over the prefix into your configuration, but note that `check_extra_dictionaries` will probably not match, so using:

```yaml
  with:
    dictionary_source_prefixes: '{"cspell": "https://raw.githubusercontent.com/check-spelling/cspell-dicts/v20220427/dictionaries/"}'
```

Will result in the same warning, but it will be non-fatal:

```
Failed to retrieve cspell:public-licenses/src/generated/public-licenses.txt -- https://raw.githubusercontent.com/check-spelling/cspell-dicts/v20220427/dictionaries/public-licenses/src/generated/public-licenses.txt (dictionary-not-found)
```

#### Use multiple prefixes

In order to retain the `check_extra_dictionaries` behavior, while still retaining the old dictionary reference, and without having long urls in `extra_dictionaries`, you can add additional prefixes to `dictionary_source_prefixes`.

In this example, the default for `dictionary_source_prefixes` is `{"cspell": "https://raw.githubusercontent.com/check-spelling/cspell-dicts/v20220814/dictionaries/"}` and the previous default was `{"cspell": "https://raw.githubusercontent.com/check-spelling/cspell-dicts/v20220427/dictionaries/"}`. By changing the previous default's prefix to `cspell0` and copying over the current default, it's possible to use dictionaries from both and a manner that might be slightly easier to read:

```diff
   with:
+    dictionary_source_prefixes: '
+      {
+        "cspell": "https://raw.githubusercontent.com/check-spelling/cspell-dicts/v20220814/dictionaries/",
+        "cspell0": "https://raw.githubusercontent.com/check-spelling/cspell-dicts/v20220427/dictionaries/"
+      }'
     extra_dictionaries:
       cspell:aws/aws.txt
       cspell:filetypes/filetypes.txt
-      cspell:software-terms/softwareTerms.txt
+      cspell0:software-terms/softwareTerms.txt
```

# bad-dictionary-source-prefixes

This happens if [`dictionary_source_prefixes`](https://github.com/check-spelling/check-spelling/wiki/Configuration#dictionary_source_prefixes) cannot be parsed as a json dictionary.

## <a id="bad-dictionary-source-prefixes-r"></a>Resolution

Find the configured value and fix it. You can copy a version from the [action](https://github.com/check-spelling/check-spelling/blob/main/action.yml) or from [spell-check-this](https://github.com/check-spelling/spell-check-this/). In many cases you can omit the value and rely on check-spelling's default.

# candidate-pattern

```
Notice: src/Stack/Build/Source.hs:214:1 ... 1, Notice - Line matches candidate pattern `(?:^|[\t ,"'`=(])-\[DPWXYLlf](?=\[A-Z]{2,}|\[A-Z]\[a-z]|\[a-z]{2,})` (candidate-pattern)
```

The report will also include an entry like:

```perl
# hit-count: 169 file-count: 40
# Compiler flags
(?:^|[\t ,"'`=(])-[DPWXYLlf](?=[A-Z]{2,}|[A-Z][a-z]|[a-z]{2,})
```

The [line in question](https://github.com/commercialhaskell/stack/blob/f3a167873f6081751babb8a6bb17de7c96f4d8a2/src/Stack/Build/Source.hs#L214) is:

```hs
    , concat [["-fhpc"] | isLocal && toCoverage (boptsTestOpts bopts)]
```

👩‍🔬 In a version after 0.0.20, as part of [[Suggest patterns|Feature: Suggest patterns]], you can provide a `candidate.patterns` file.

If a line in a file (that isn't _excluded_), and after being filtered for patterns has word-like items that aren't in the dictionary,
then those lines will be checked against _candidate patterns_. Each candidate will report separately against each line.

If a candidate pattern appeals to you, you can (tinker with, and) add it to `patterns`.

Simple comment lines `# ` preceding a candidate line will be included in the output for candidates in the comment in the report.

In order to give users a chance to understand how useful a given candidate is, a couple of lines that match each pattern are reported.
Version 0.0.22 will highlight the matching part of the line when SARIF reporting is enabled.

## <a id="candidate-pattern-r"></a>Resolution

If the pattern seems sensible, open the `patterns.txt` file.

If a similar pattern already exists, you might want to merge the changes.

Otherwise, you can add the pattern:

```perl
# hit-count: 169 file-count: 40
# Compiler flags
(?:^|[\t ,"'`=(])-[DPWXYLlf](?=[A-Z]{2,}|[A-Z][a-z]|[a-z]{2,})
```

Or, if you've decided that the candidate pattern doesn't make sense for the repository, you can remove it from or comment it out in the `candidate.patterns` file.

## candidate-pattern with check_file_names file with use_sarif

If you're using [`check_file_names`](https://github.com/check-spelling/check-spelling/wiki/Configuration#check_file_names) and [`use_sarif`](https://github.com/check-spelling/check-spelling/wiki/Configuration#use_sarif) with the [SARIF Viewer](https://marketplace.visualstudio.com/items?itemName=MS-SarifVSCode.sarif-viewer) for [Visual Studio Code](https://code.visualstudio.com/) and a [suggested pattern|Feature:-Suggest-patterns] matches a file path, the location will be listed as `paths-of-checked-files.txt` and VS Code will not be able to identify the actual file.

### Suggestions for candidate pattern matching paths-of-checked-files.txt

* You can download the SARIF json and open it to identify the matched file.
* You can use [Looking for items locally] to generate a `$files` environment variable and dump that to a file. If you search that file using a case-sensitive regular expression for the suggested pattern, you should be able to identify the file.
* Often files that match patterns themselves are worth excluding, so you might consider adding the pattern or a variation to [`excludes`|Configuration Examples: excludes] instead of [`patterns`|Configuration Examples: patterns]

# unsupported-repo-notation

`spell_check_this` expects a repository and revision of the form `owner/repository@revision`

If the revision you selected doesn't work, feel free to file a bug with a public example (it's certainly possible the pattern is too strict).

# unsupported-configuration

## `only_check_changed_files` and `use_sarif`

- `only_check_changed_files` will only check certain files
- `use_sarif` generates a report which GitHub will diff against a previous report with anything missing being marked as resolved

You can choose one or the other. By default, check-spelling favors the former. If you want to use the latter, you'll have to turn off the former.

## <a id="use-sarif-and-security-events-write"></a>`use_sarif` and `security-events: write`

To [upload SARIF results](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/uploading-a-sarif-file-to-github), `use_sarif` needs `security-events: write`.

### <a id="use-sarif-and-security-events-write-r"></a>Resolution

If you want to use sarif, add:

```yaml
permissions:
  security-events: write
```

to the `job` that contains the `use_sarif` configuration.

Alternatively, you can remove `use_sarif: ...` from the job in which case the classic error reporting mechanism will be used.

## <a id="use-sarif-and-private-repositories"></a>`use_sarif` and private repositories

GitHub SARIF processing requires GitHub Advanced Security to be enabled.

This is possible for Public repositories on GitHub.com and for Enterprise Repositories, but it's possible that you can't use it with Private repositories on GitHub.com.

### <a id="use-sarif-and-private-repositories-r"></a>Resolution

- If your repository doesn't need to be private (for example, you accidentally create it as a private repository), you can change it to public
- Switch to an enterprise plan (?)
- Remove `use_sarif`
- If you have a use for the SARIF output beyond GitHub's handling, please file a bug describing your use case -- it's possible to adjust the code to handle this case, but this wasn't supported in the initial implementation, so you are here.

## <a id="use-sarif-and-act"></a>`use_sarif` and `act`

You can try setting [`GITHUB_TOKEN`](https://github.com/nektos/act#github_token).

This isn't supported and is unlikely to work.

Eventually provisions will be made to generally expose the artifact itself. There is an artifact server which could help....

## <a id="check-extra-dictionaries-in-pr-trusted-keys-load-config-from"></a>`check_extra_dictionaries` in `pr-trusted-keys` of `load-config-from`

In [v0.0.26](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.26), `check_extra_dictionaries` isn't supported in `pr-trusted-keys`.

This is fixed in prerelease and should be available in [v0.0.27](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.27).

### <a id="check-extra-dictionaries-in-pr-trusted-keys-load-config-from-r"></a>Resolution

- Upgrade to prerelease or [v0.0.27](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.27).
- Don't set `check_extra_dictionaries` in `pr-trusted-keys`, and don't override `cspell` in `dictionary_source_prefixes` -- instead retain the value for `cspell` from the version of check-spelling and define an alternative prefix for custom dictionaries (e.g. `cspell1`).

# unsupported-configuration-event

GitHub periodically adds new [events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows).

In order to work, check-spelling needs to understand the event structure and how to handle it.

## <a id="unsupported-configuration-event-r"></a>Resolution

### If there is a similar supported event

Sometimes you can use the [`event_aliases`](https://docs.check-spelling.dev/Configuration#eventaliases):

```yml
with:
   ...
   event_aliases: '{"merge_group":"pull_request"}'
```

Where each key is the name of an unsupported event and the corresponding value is a supported event that you believe should handle the event. The main supported events to which you are likely to map events are `push` and `pull_request`.

### Otherwise

If the event isn't supported, and there isn't a corresponding supported event you can do one of the following:
- If the workflow is only used for check-spelling, remove the event from `on:`.
- If the workflow is shared with other actions, use an `if:` for the job/step to skip the `check-spelling` job/step for that event.
- If you want check-spelling to support the event, check for a [request](https://github.com/check-spelling/check-spelling/issues?q=is%3Aissue%20state%3Aopen%20unsupported-configuration-event), and if there isn't one, [file a ticket](https://github.com/check-spelling/check-spelling/issues/new?title=[unsupported-configuration-event]%20name_of_unsupported_event&body=Describe%20what%20you%20want%20the%20event%20to%20do.).

# unsupported-task

Normally tasks are automatically provided as an output from check-spelling (usually of the form `task: ${{ needs.spelling.outputs.followup }}`), it's possible that the configuration for this has been corrupted.

Check the workflow configuration.

## <a id="unsupported-task-r"></a>Resolution

Configure a supported task.

Supported tasks are:
- collapse_previous_comment
- comment
- hash-dictionaries
- pr_head_sha
- spelling
- update

# minified-file

The file has really long lines. It's probably minified.

## <a id="minified-file-r"></a>Resolution

- If it's minified, add it to excludes
- If certain lines are really long because they contain inline minified content, add a pattern that matches that content
- If it really should be checked, you can suppress the check by adding `minified-file` to `with:`/`disable_checks:`, e.g.:
  ```yaml
  with:
    disable_checks: minified-file
  ```
- If you think the heuristic should be improved, please file a bug with an example

# duplicate-extra-dictionary

This can happen if you have the same entry multiple times in `extra_dictionaries`.

## <a id="duplicate-extra-dictionary-r"></a>Resolution

Remove duplicate entries. check-spelling will ignore duplicate instances.

# required-download-failed

Nothing on the internet is guaranteed to be 💯% reliable. Sometimes a server will be unable to offer content.

Unfortunately, most programs have required content and won't work without it. If you see this message, e.g.:

```
Failed to download https://raw.githubusercontent.com/check-spelling/check-spelling/dictionary-20200211/dict.txt (to /tmp/tmp.PqDJv9CiN8) (required-download-failed)
```

Then you've run into a case where check-spelling needed a resource (here, the dictionary), and the server it asked returned an error.

Because the dictionary is required in order to determine whether things are misspelled, check-spelling gave up.

## <a id="required-download-failed-r"></a>Resolution

Most of the time, this will be a transient error, you can click the [`Re-run jobs` drop down and select `Re-run failed jobs`](https://docs.github.com/en/actions/managing-workflow-runs/re-running-workflows-and-jobs#re-running-failed-jobs-in-a-workflow).

It's possible that your workflow is misconfigured and is pointing to a resource that doesn't exist (whether because it was removed or someone made an error), in which case you'll have to identify a correct URL and update the workflow.

If the version of check-spelling was recently upgraded (this can happen if you're using `@main`, especially if you're using `@prerelease`, or if you're using another action which wraps check-spelling), then it's possible that the configuration is now referencing a version of a resource that doesn't exist.

### Examples

```
Failed to retrieve cspell:bash/bash-words.txt -- https://raw.githubusercontent.com/check-spelling/cspell-dicts/v20230502/dictionaries/bash/bash-words.txt (dictionary-not-found)
```

Between [v20220816](https://github.com/check-spelling/cspell-dicts/releases/tag/v20220816) and [v20230502](https://github.com/check-spelling/cspell-dicts/releases/tag/v20230502), a number of the dictionaries were renamed, mostly changing from `foo/bar.txt` to `foo/dict/bar.txt`, so, for this one, `cspell:bash/bash-words.txt` would become `cspell:bash/dict/bash-words.txt`.



# check-file-path

If you have enabled [[Check filenames and paths|Feature: Check filenames and paths]] with [`check_file_names: 1`](https://github.com/check-spelling/check-spelling/wiki/Configuration#check_file_names), then in addition to checking the contents of files, check-spelling will check the file paths.

A reported item will correspond to a portion of a file path, possibly a folder, possibly a file name, or possibly the file extension. Initially, a bunch of the items listed will be false positives, but it's quite possible that one or two of them will be misspellings.

    Error: .github/workflows/graphql-inspector.yml:1:9 ... 18, Error - `workflows` is not a recognized word. (check-file-path)
    Error: .github/workflows/graphql-inspector.yml:1:37 ... 40, Error - `yml` is not a recognized word. (check-file-path)

In the log form, the numbers `9 ... 18` refer to character offsets within the file path. Here `9 ... 18` refers to `workflows` and `37 ... 40` refer to `yml` for the same file path.

## Identifying the problematic items

- If you enabled [[Summary Table|Feature: Summary Table]] with [`summary_table: 1`](https://github.com/check-spelling/check-spelling/wiki/Configuration#summary_table) and there is enough space, the individual paths should appear in the details table.
- If you enabled [[SARIF output|Feature: SARIF output]] with [`use_sarif: 1`](https://github.com/check-spelling/check-spelling/wiki/Configuration#use_sarif) and the repository is public (or is private and has advanced security enabled) and you are a member of the security group / an owner/admin, then individual items should appear in the SARIF report.
- You can find them listed in the `Spell check` section of the Action log (they should have `(check-file-path)` on each line).

## <a id="identifying-the-problematic-items-r"></a>Resolution

For false positives, you can add entries to `expect.txt` or `allow.txt` (this is an especially good idea if you're using a term as a term of art, e.g. `graphql`) just as if the items were found in the files themselves, or add patterns to `patterns.txt`.

If the file / directory is misspelled, you'll need to use `git mv` to rename it.

- You may also need to update any references.
  - It's possible references may live outside the repository. If that's the case, you may need to leave temporary shims (just as with fixing misspelled public APIs).

# token-is-substring

check-spelling tries to find "words" in your repository that it doesn't have in the dictionaries you've configured. It does that by applying heuristics to identify word boundaries. It also allows you to apply patterns to mask portions of lines  (but it doesn't keep track of where things were when it does this). Most likely as a result of some patterns in the configuration, it found a "word" that wasn't in the dictionary, but when it looked through the line w/o applying the patterns, it couldn't determine where the word was.

Most of the time, the fault is in pattern definitions, especially patterns that consume part of a word.

Sometimes the fault is due to an internal pattern (mostly aliases for fancy apostrophes to simple apostrophes, or collapsing apostrophes).

⚠️ If this flags to the first line of a file and you have `check_file_names` enabled, it's possible it's warning about the file path as opposed to the line. A distinct warning will probably be added for this case at a later time.

## <a id="token-is-substring-r"></a>Resolution

- Consider adding a `\b` or `\s` to the edges of your pattern.
- It's possible to add the items to expect or to the dictionary if they're really correct.
- See [[Warning about substring matches|Feature: Warning about substring matches]] for more advice.

# summary-table-skipped

When producing a [[Summary Table|Feature: Summary Table]], if sections would cause the Summary to exceed its size limit, they'll be dropped.

## <a id="summary-table-skipped-r"></a>Resolution

Remove items

- If there are suggested dictionaries, resolve them/disable the feature
- Expand the dictionary by adding items to `allow.txt` or including additional `extra_dictionaries`
- If there are too many forbidden items, remove some from `line_forbidden.patterns`
- If there are pattern suggestions add them to `patterns.txt` or remove them from `candidate.patterns`
- If files trigger too many items, skip them with `exclude.txt`
- Focus on specific files with `only.txt`

# summary-tables-error

There was an error building [[Summary Tables|Feature: Summary Table]].

## <a id="summary-tables-error-r"></a>Resolution

Please [review the list of known 🐛 bugs](https://github.com/check-spelling/check-spelling/issues?q=is%3Aissue%20%22summary-tables-error%22) and if you cannot find one that matches this case, please [file a 🐛 bug](https://github.com/check-spelling/check-spelling/issues/new?title=%5Bsummary-tables-error%5D%20scenario&body=Please%20provide%20details+preferably%20including%20a%20link%20to%20a%20workflow%20run,%20the%20configuration%20of%20the%20repository,%20and%20anything%20else%20you%20may%20know%20about%20the%20problem%2e).

# slow-file

When processing a file, if the time to parse exceeds the `splitter_timeout` environment variable, parsing will stop.

## <a id="slow-file-r"></a>Resolution

- Add the file to `excludes.txt`
- Adjust patterns to improve parsing behavior
- Increase [`splitter_timeout`](https://github.com/check-spelling/check-spelling/wiki/Feature%3A-Parsing-Timeouts#configuration)

# slow-file-list

If you're using [`check_file_names`](https://github.com/check-spelling/check-spelling/wiki/Configuration#check_file_names) and the file list is too long or the patterns for it collectively are too long, it might not be possible to check them.

## <a id="slow-file-list-r"></a>Resolution

- Disable [`check_file_names`](https://github.com/check-spelling/check-spelling/wiki/Configuration#check_file_names)
- Adjust patterns to improve parsing behavior
- Increase [`splitter_timeout`](https://github.com/check-spelling/check-spelling/wiki/Feature%3A-Parsing-Timeouts#configuration)

# ignored-expect-variant

check-spelling looks for items not in the dictionary, once it finds them, it checks those items against the expect file. If words are in expect (and found), they will be used to cover additional variations (variants). If a word is covered by a base word, then it doesn't need to be explicitly listed again by its variant, and check-spelling will warn you about the superfluous entry.

English / programming have interesting ways of handling proper nouns.

In general, a term might be written as `MICROSOFT`, it's reasonable to decide that this is ok for use in a project.
Doing this doesn't tend to mean that using `Microsoft` or `microsoft` would be acceptable.

OTOH, once you've decided that `Microsoft` is acceptable, it's likely that you'll also accept `MICROSOFT` (e.g. as a constant or in some ALL CAPS SENTENCE) while still not allowing `microsoft`.

If you decide that `microsoft` is acceptable, then it's likely that you'll also accept `Microsoft` (e.g. as the first word in a sentence).

`expect.txt` is parsed with the assumption that only the most general form that's found in your code is listed.

Similarly, if you use the term `widgit`, you might write it in a plural as `widgits`. If you include `widgit` in `expect`, you don't need to include `widgits` as check-spelling will assume that you are ok with that plural.

## <a id="ignored-expect-variant-r"></a>Resolution

- Remove the extraneous entry/entries from `expect.txt` -- the included `apply.pl` suggestions should help with this
- Replace the forms that are present with a strictly lowercase form
- Add forms to `allow.txt` which doesn't have this behavior

# update-expect-variant

check-spelling looks for items not in the dictionary, once it finds them, it checks those items against the expect file. If words are in expect (and found), they will be used to cover additional variations (variants). If multiple variations of a word are found but the base word isn't present, the base word will be suggested instead.

English / programming have interesting ways of handling proper nouns.

If you've used `CLSIDs` and `Clsids`, the common form is `clsids`, and that's the form that should be added to `expect.txt`.
If you only want to allow `CLSIDs` and `Clsids`, but not `clsids`, you can add those two forms to `allow.txt`.

## <a id="update-expect-variant-r"></a>Resolution

- Replace the entries in `expect.txt` with the suggested form
- Add forms to `allow.txt` which doesn't have this behavior

# no-files-to-check

Check Spelling works by reviewing files and identifying problems with them.

It can be configured to check out the repository for you, or you can check out the repository in the workflow job before using the action. Without checking out files, it won't find any files to check.

You can configure which files it should check by using [excludes](https://github.com/check-spelling/check-spelling/wiki/Configuration#excludes) and [only](https://github.com/check-spelling/check-spelling/wiki/Configuration#only).

## <a id="no-files-to-check-r"></a>Resolution

- Check out the repository
  - Add `checkout: true` to the `step` `uses: check-spelling/check-spelling@...`'s `with:` block, or
  - Add a `uses: actions/checkout@...` step before the `uses: check-spelling/check-spelling@...` step
- Remove entries from [excludes](https://github.com/check-spelling/check-spelling/wiki/Configuration#excludes)
- Adjust or add items in [only](https://github.com/check-spelling/check-spelling/wiki/Configuration#only)
- Review the contents of the repository and compare against both

# noisy-file-list

[[Check filenames and paths|Feature: Check filenames and paths]] results in a list of file paths to be checked as if it was the contents of a file. The general [noisy-file](#noisy-file) heuristic has triggered on the file list itself.

## <a id="noisy-file-list-r"></a>Resolution

- Turn off [[Check filenames and paths|Feature: Check filenames and paths]].
- Add file path words to the dictionary (`allow.txt`).
- Add file paths to patterns (`patterns.txt`) to exclude noisy file paths.

# noisy-commit-message

[[Check commit messages|Feature: Check commit messages]] results in a set of commit messages checked as if they are the contents of a file/files. The general [noisy-file](#noisy-file) heuristic has triggered on the one of these files.

## <a id="noisy-commit-message-r"></a>Resolution

- Remove `commit` or `commits` from [[Check filenames and paths|Feature: Check commit messages]].
- Add commit message words to the dictionary (`allow.txt`).
- Use patterns (`patterns.txt`) to mask tokens.

# noisy-pr-title

[[Check commit messages|Feature: Check commit messages]] results in the PR title checked as if is the contents of a file. The general [noisy-file](#noisy-file) heuristic has triggered on this file.

## <a id="noisy-pr-title-r"></a>Resolution

- Remove `title` from [[Check filenames and paths|Feature: Check commit messages]].
- Add PR title words to the dictionary (`allow.txt`).
- Use patterns (`patterns.txt`) to mask tokens.

# noisy-pr-description

[[Check commit messages|Feature: Check commit messages]] results in the PR description checked as if is the contents of a file. The general [noisy-file](#noisy-file) heuristic has triggered on this file.

## <a id="noisy-pr-description-r"></a>Resolution

- Remove `description` from [[Check filenames and paths|Feature: Check commit messages]].
- Add PR description words to the dictionary (`allow.txt`).
- Use patterns (`patterns.txt`) to mask tokens.

# empty-file

In [v0.0.26](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.26).

If a configuration file is empty. This is an optional notice. It is usually not a problem.

# utf16-surrogate

In [v0.0.22](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.22).

See [utf16-surrogate-file](#utf16-surrogate-file) below.

# utf16-surrogate-file

If a file contains utf16 surrogates, it'll be flagged.

This event was renamed from `utf16-surrogate` to `utf16-surrogate-file` in [v0.0.23](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.23).

check-spelling is designed for utf-8 based files, so a file containing a utf-16 surrogate should be a reasonably good indication that the file won't contain content check-spelling can handle.

## <a id="utf16-surrogate-file-r"></a>Resolution

- Add the file to `excludes.txt`
- If the heuristic is wrong, please file a bug.
- You can manually use `uses: actions/checkout@...` and then add a `run` step that converts from utf16 to utf8, e.g. using `iconv`:

  ```sh
  (
    intermediate=$(mktemp);
    for file in $utf16_files; do
      iconv -f utf-16le -t utf-8 "$file" -o "$intermediate" &&
        mv "$intermediate" "$file"
    done
  )
  ```

  -- Note that this is untested -- please send feedback if you try using it.

# sarif-generation-failed

If you encounter this, then check-spelling's SARIF module misbehaved. Sorry about that.

## <a id="sarif-generation-failed-r"></a>Resolution

Please [review known `sarif-generation-failed` bugs](https://github.com/check-spelling/check-spelling/issues?q=is%3Aissue%20sarif-generation-failed) and if you don't find a match, [file a bug](https://github.com/check-spelling/check-spelling/issues/new).

# unclosed-block-ignore

A [[Block Ignore|Feature: Block Ignore]] rule's start pattern matched content in the file, but the corresponding end tag wasn't found.

As a result, all content after the begin tag was ignored.

Note that this feature is experimental, it's possible you've encountered a bug.

## <a id="unclosed-block-ignore-r"></a>Resolution

- If you believe the behavior is incorrect, please [file a bug](https://github.com/check-spelling/check-spelling/issues/new).
- If the end token really isn't present, consider adjusting your begin/end tokens.

# unclosed-block-ignore-begin

A [[Block Ignore|Feature: Block Ignore]] rule's start pattern matched content in the file, but the corresponding end tag wasn't found.

As a result, all content after the begin tag was ignored.

For convenience, there should be a corresponding report [`unclosed-block-ignore-end`](#unclosed-block-ignore-end) that lists the marker that it was expected to find.

Note that this feature is experimental, it's possible you've encountered a bug.

## <a id="unclosed-block-ignore-begin-r"></a>Resolution

- If you believe the behavior is incorrect, please [file a bug](https://github.com/check-spelling/check-spelling/issues/new).
- If the end token really isn't present, consider adjusting your begin/end tokens.
- One approach is to pick a new more specific begin token for the specific instance that would be hit first (but ideally only in this file) and a new end token that appears _after_ the begin token that doesn't have a matching end token.

# unclosed-block-ignore-end

A [[Block Ignore|Feature: Block Ignore]] rule's start pattern matched content in the file, but the corresponding end tag wasn't found. The specific end marker should be listed in the report.

As a result, all content after the begin tag was ignored.

For convenience, there should be a corresponding report [`unclosed-block-ignore-begin`](#unclosed-block-ignore-begin) that lists the marker that started the unclosed block ignore.

Note that this feature is experimental, it's possible you've encountered a bug.

## <a id="unclosed-block-ignore-end-r"></a>Resolution

- If you believe the behavior is incorrect, please [file a bug](https://github.com/check-spelling/check-spelling/issues/new).
- If the end token really isn't present, consider adjusting your begin/end tokens.
- One approach is to pick a new more specific begin token for the specific instance that would be hit first (but ideally only in this file) and a new end token that appears _after_ the begin token that doesn't have a matching end token.

# missing-on-pull-request-event

The [`suppress_push_for_open_pull_request`](https://github.com/check-spelling/check-spelling/wiki/Configuration#suppress_push_for_open_pull_request) configuration expects there to be an `on:` containing `pull_request` or `pull_request_target` -- if it isn't found, there wouldn't be a place for check-spelling to run.

Instead of leaving users without a run, the `suppress_push_for_open_pull_request` configuration will be ignored. 

## <a id="missing-on-pull-request-event-r"></a>Resolution

- Add a `pull_request` or `pull_request_target` event to the `on:` block in the workflow.
- Remove `suppress_push_for_open_pull_request` from the check-spelling configuration.
- If you believe the behavior is incorrect, please [file a bug](https://github.com/check-spelling/check-spelling/issues/new).

# missing-merge-head

This is known to happen when a PR is reopened. check-spelling as of [v0.0.23](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.23) should be able to check spelling, but will not be able to upload a SARIF report as that requires information about the PR merge commit.

Reruns of a check-spelling job for a merged PR (prior to [v0.0.26](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.26)) will not work as GitHub will never recreate the merge head for a merged PR. You can create a new PR.

## <a id="missing-merge-head-r"></a>Resolution

It's possible that the commit will be regenerated, but the simplest thing to do is to push a new commit.

# missing-checkout

There wasn't a checked out repository in the configured location.

## <a id="missing-checkout-r"></a>Resolution

Check out the repository:
- Add `checkout: true` to the `step` `uses: check-spelling/check-spelling@...`'s `with:` block, or
- Add a `uses: actions/checkout@...` step before the `uses: check-spelling/check-spelling@...` step

# excludes-generation-failed

Prior to [0.0.27](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.27), [only_check_changed_files](https://github.com/check-spelling/check-spelling/wiki/Configuration#only_check_changed_files) would trigger this message.

One of the lines in `excludes.txt` (or equivalent) tripped up the `SuggestsExcludes` code.

_Note that this is not necessarily reported as an event, but it may appear as an annotation or in the log._

The `SuggestsExcludes` implementation may have bugs (and does as of [0.0.24](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.24)).

If an error is encountered in `SuggestsExcludes`, check-spelling won't be able to suggest additional excludes, but it should otherwise function.

## <a id="excludes-generation-failed-r"></a>Resolution

* If you're using [only_check_changed_files](https://github.com/check-spelling/check-spelling/wiki/Configuration#only_check_changed_files) and [0.0.26](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.26) you can try the version after [0.0.26](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.26) or prerelease, or just ignore the message.
* If you're using [0.0.24](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.24) you can try version [0.0.25](https://github.com/check-spelling/check-spelling/releases/tag/v0.0.25) or later.
* If you find one in a version after the fix for https://github.com/check-spelling/check-spelling/issues/85, please search for additional issues, and if you don't find one, please [file a ticket](https://github.com/check-spelling/check-spelling/issues/new).

# binary-file

When [[magic file detection|Feature: Detect binary files]] is enabled, some files may be identified as binaries and thus skipped.

## <a id="binary-file-r"></a>Resolution

* Add the files to `excludes.txt`.
* Disable detection by using `use_magic_file: 0`.
* If the file should not be identified as a binary file, please search for an issue, and if you don't find one, please [file a ticket](https://github.com/check-spelling/check-spelling/issues/new).

# homoglyph-word

When [[Flag homoglyphs in words|Feature: Flag homoglyphs in words]] is enabled, if a homoglyph is detected and the corresponding character would result in a word in the dictionary, it will be flagged.

## <a id="homoglyph-word-r"></a>Resolution

* If the homoglyph is unintentional, replace the word with the suggested correction.
* If the character shouldn't be treated as a homoglyph, it can be removed from the homoglyph list.
* If the feature isn't working / desirable, it can be disabled with `check-homoglyphs: false`

# missing-rule-definition

Each event in check-spelling should have a definition in check-spelling's `sarif.json` file which in turn should link to a specific event description (in this document). Unfortunately, if you're reading this because you clicked a link from a GitHub event, then that means that there was an event in check-spelling that isn't documented in `sarif.json`.

## <a id="missing-rule-definition-r"></a>Resolution

Please search for an issue, and if you don't find one, please [file a ticket](https://github.com/check-spelling/check-spelling/issues/new); include as much detail about the occurrence as possible.

# single-line-file

The file has a single very long line. As these files tend to be minified files, it was skipped.

## <a id="single-line-file-r"></a>Resolution

* Add the files to `excludes.txt`.
* Split the file into multiple lines. For markdown files you can generally insert single newlines anywhere, but splitting between `. ` is a good practice.
* Disable detection by adding `single-line-file` to [`disable_checks`](https://github.com/check-spelling/check-spelling/wiki/Configuration#disable_checks).
* If you have a good reason for the file to be a single line file and have check-spelling check its spelling, please search for an issue, and if you don't find one, please [file a ticket](https://github.com/check-spelling/check-spelling/issues/new) including an explanation of your use case.

# checkout-failed-unknown-cause

GitHub [actions/checkout](https://github.com/actions/checkout) can fail for various reasons. When [checkout](https://github.com/actions/checkout) fails, check-spelling tries to identify known reasons and offer advice, but sometimes it just doesn't know what to say. You can help by reporting your failures...

## <a id="checkout-failed-unknown-cause-r"></a>Resolution

1. Check for [🐛s about `checkout-failed-unknown-cause`](https://github.com/check-spelling/check-spelling/issues?q=is%3Aissue%20checkout-failed-unknown-cause%20).
2. If none match your problem, please [open a 🐛 bug report](https://github.com/check-spelling/check-spelling/issues/new?title=[checkout-failed-unknown-cause]%20scenario&body=Please%20provide%20details+preferably%20including%20a%20link%20to%20a%20workflow%20run,%20the%20configuration%20of%20the%20repository,%20and%20anything%20else%20you%20may%20know%20about%20the%20problem.).

# unused-config-file

A file was found in the configuration directory and wasn't used. This could be because:
* Support was dropped
* It's from a future version
* Multiple supported files for the same feature were present. Only one will be used (newer file names are favored over deprecated/soon to be deprecated names/formats)
* Both a single file and a directory for the same feature (only one of the two will be used)
* The filename is misspelled
* A random file was placed in the configuration directory -- there's nothing wrong with this, the message should not be a warning/error, it's just informative.

## <a id="unused-config-file-r"></a>Resolution

If you weren't expecting this message, you should determine which case applies, possibly by reading release notes/checking where you got the file and update (filenames, or versions) as applicable.

# no-new-commits-to-check

The [check_commit_messages](https://github.com/check-spelling/check-spelling/wiki/Configuration#check_commit_messages) feature is intentionally not retroactive. If the first commit changing this feature isn't followed by another commit in the same push, this event will be reported.

## <a id="no-new-commits-to-check-r"></a>Resolution

This is purely informative. Future commits added to a branch or PR with this setting active will be checked.

# check-for-bug-report

check-spelling encountered something unexpected.

## <a id="check-for-bug-report-r"></a>Resolution

Please [check for a bug report](https://github.com/check-spelling/check-spelling/issues/?q=is%3Aissue) relating to the issue.

# broken-configuration

The configuration is broken.

## <a id="broken-configuration-r"></a>Resolution

The fix will depend on the error, but assuming the reported problem is `INPUT_DICTIONARY_URL`, the fix would be to ensure `dictionary_url` is either set to a proper value or not specified (such that the defaults are used).

# empty-github-repository

The [`GITHUB_REPOSITORY` environment variable](https://docs.github.com/en/actions/reference/workflows-and-actions/variables#default-environment-variables) was empty.

## <a id="empty-github-repository-r"></a>Resolution

Review the [list of known 🐛 bugs](https://github.com/check-spelling/check-spelling/issues?q=is%3Aissue%20%22empty-github-repository%22) and if you cannot find one that matches this case, please [file a 🐛 bug (empty-github-repository)](https://github.com/check-spelling/check-spelling/issues/new?title=%5Bempty-github-repository%5D%20scenario&body=Please%20provide%20details+preferably%20including%20a%20link%20to%20a%20workflow%20run,%20the%20configuration%20of%20the%20repository,%20and%20anything%20else%20you%20may%20know%20about%20the%20problem%2e).

# migrate-underscores-to-dashes

GitHub action inputs seem to favor [`kebab-case`](https://en.wikipedia.org/wiki/Kebab_case) over [`snake_case`](https://en.wikipedia.org/wiki/Snake_case).

check-spelling has a number of configuration items which were written using snake_case before the author realized this wasn't the preferred style. There is some work to switch.

check-spelling internally maps both forms to the same configuration value but insists that only one value be specified for any particular configuration.

## <a id="migrate-underscores-to-dashes-r"></a>Resolution

Check to see if you are using both `this-form: ...` and `this_form: ...` for specific inputs and remove one. In general, check [[Configuration]] for the recommended style for each input.

# out-of-bounds-symbolic-link

Symbolic link points outside repository

## <a id="out-of-bounds-symbolic-link-r"></a>Resolution

Add file to excludes.

# unexpected-input-value

Unexpected input value. GitHub Personal Access Tokens are only supported as inputs for `token` input parameters (including `GH_TOKEN`).

## <a id="unexpected-input-value-r"></a>Resolution

- Check the workflow configuration.
  - If you committed a personal access token into the repository, you will need to rotate the secret (and not commit the replacement).
  - If you're using a `${{ secrets.VALUE }}`, it should work as long as the field is a `token` input, if it doesn't work, please check for a bug report.

# rate-limit-hit

API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID ... and timestamp .... 

## <a id="rate-limit-hit-r"></a>Resolution

- Contact GitHub Support
- It might be possible to set up a github personal access token
