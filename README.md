# 🌀 Shortscan

An IIS short filename enumeration tool.

## 🔧 Custom Fork Information

**Fork Status**: Enhanced local version with upstream PRs applied
**Cloned Date**: October 21, 2025
**Upstream Repository**: [bitquark/shortscan](https://github.com/bitquark/shortscan)
**Fork Repository**: [irsdl/shortscan](https://github.com/irsdl/shortscan)

### Applied Upstream Pull Requests

This fork includes the following upstream PRs that have not yet been merged into the main repository:

| PR # | Status | Title | Author | Description |
|------|--------|-------|--------|-------------|
| [#16](https://github.com/bitquark/shortscan/pull/16) | ✅ Applied | Added support for detecting Source Code Disclosure while autocomplete | ke0ge | Adds `replaceBinALLOCATION()` function to handle `bin::$INDEX_ALLOCATION` paths for downloading .DLL files. Use `--autocomplete method` to avoid timeout issues with large DLL files. |
| [#23](https://github.com/bitquark/shortscan/pull/23) | ✅ Applied | Implemented rate limit for shortscan cmd | soerlemans | Adds `-r` flag for rate limiting (supports fractional values like `-r 0.2` for 1 request every 5 seconds). Includes `delayRequest()` function to prevent overwhelming targets during bug bounty testing. |
| [#24](https://github.com/bitquark/shortscan/pull/24) | ✅ Applied | Updated error handling on inaccessible servers | sp0ilerr | Improves error handling to continue execution when a server is inaccessible, allowing batch scans to proceed even when encountering unreachable servers. |

### Custom Enhancements

Additional features implemented in this fork:

| Feature | Description |
|---------|-------------|
| Multiple Wordlists (`-w`) | Support for specifying multiple wordlist files using multiple `-w` flags. Wordlists are merged with automatic deduplication. Supports mixing plain text and rainbow table formats. Rainbow table entries take priority when duplicates are found. |
| Relaxed Match Mode (`-R`) | Enables detection of tentative matches where the final status matches the negative marker. Useful for Jakarta/CFM files that can be loaded via their 8.3 short filenames. Tentative matches are marked with yellow color in human output and `"tentative": true` in JSON output. |
| Case-insensitive `INDEX_ALLOCATION` | The `replaceBinALLOCATION()` function now uses case-insensitive matching for `bin::$INDEX_ALLOCATION` paths. |
| WAF Evasion | Changed session identifier from `(S(x))` to `(S(d))` to avoid detection by sensitive WAFs. |

### Integration Notes

- All three PRs have been successfully merged on the `merge-upstream-prs` branch
- Merge conflict between PR #23 and PR #16 in `shortscan.go` has been resolved (both `delayRequest()` and `replaceBinALLOCATION()` functions coexist)
- The `main` branch is kept in sync with `upstream/main` for easier future updates

### Future Upstream Synchronization

When updating from upstream in the future:

1. **If these PRs are merged upstream**: Simply fetch and merge from upstream/main - no conflicts expected
2. **If these PRs remain unmerged**: Reapply them after syncing with upstream/main
3. **If upstream changes conflict with these PRs**: Manual conflict resolution will be needed

To check upstream PR status before syncing:
```bash
# Check if PRs are still open
git fetch upstream
# Visit https://github.com/bitquark/shortscan/pulls to verify PR status
```

## Functionality

Shortscan is designed to quickly determine which files with short filenames exist on an IIS webserver. Once a short filename has been identified the tool will try to automatically identify the full filename.

In addition to standard discovery methods Shortscan also uses a unique checksum matching approach to attempt to find the long filename where the short filename is based on Windows' propriatary shortname collision avoidance checksum algorithm (more on this research at a later date).

## Installation

### Quick install

Using a recent version of [go](https://golang.org/):

```
go install github.com/bitquark/shortscan/cmd/shortscan@latest
```

### Manual install

To build (and optionally install) locally:

```
go get && go build
go install
```

## Usage

### Basic usage

Shortscan is easy to use with minimal configuration. Basic usage looks like:

```
$ shortscan http://example.org/
```

You can also specify a file containing a list of URLs to be scanned:

```
$ shortscan @urls.txt
```

### Examples

This example sets multiple custom headers by using `--header`/`-H` multiple times:
```
shortscan -H 'Host: gibson' -H 'Authorization: Basic ZGFkZTpsMzN0'
```

To check whether a site is vulnerable without performing file enumeration use:
```
shortscan --isvuln
```

To limit the request rate (useful for bug bounty testing to avoid overwhelming targets):
```
shortscan -r 2.5 http://example.org/   # 2.5 requests per second
shortscan -r 0.2 http://example.org/   # 1 request every 5 seconds
```

To use method-based autocomplete for downloading DLL files without timeout issues:
```
shortscan --autocomplete method --fullurl http://example.org/
```

To enable relaxed matching for Jakarta/CFM files (reports tentative matches):
```
shortscan -R http://example.org/  # Enable relaxed match mode
shortscan -R -v 1 http://example.org/  # With debug logging to see status details
```

To use multiple wordlists (supports both plain text and rainbow tables):
```
# Use multiple wordlists - they will be merged with deduplication
shortscan -w custom.txt -w pkg/shortscan/resources/dll.txt http://example.org/

# Mix plain text and rainbow tables (rainbow entries take priority)
shortscan -w pkg/shortscan/resources/wordlist.txt -w custom_dll.txt http://example.org/

# Combine multiple specialized wordlists
shortscan -w aspx_files.txt -w dll_files.txt -w config_files.txt http://example.org/
```

### Advanced features

The following options allow further tweaks:

```
🌀 Shortscan v0.9.2 · an IIS short filename enumeration tool by bitquark
Usage: main [--wordlist FILE] [--header HEADER] [--concurrency CONCURRENCY] [--timeout SECONDS] [--output format] [--verbosity VERBOSITY] [--fullurl] [--norecurse] [--stabilise] [--patience LEVEL] [--characters CHARACTERS] [--autocomplete mode] [--isvuln] URL [URL ...]

Positional arguments:
  URL                    url to scan (multiple URLs can be provided; a file containing URLs can be specified with an «at» prefix, for example: @urls.txt)

Options:
  --wordlist FILE, -w FILE
                         combined wordlist + rainbow table generated with shortutil
  --header HEADER, -H HEADER
                         header to send with each request (use multiple times for multiple headers)
  --concurrency CONCURRENCY, -c CONCURRENCY
                         number of requests to make at once [default: 20]
  --timeout SECONDS, -t SECONDS
                         per-request timeout in seconds [default: 10]
  --output format, -o format
                         output format (human = human readable; json = JSON) [default: human]
  --verbosity VERBOSITY, -v VERBOSITY
                         how much noise to make (0 = quiet; 1 = debug; 2 = trace) [default: 0]
  --fullurl, -F          display the full URL for confirmed files rather than just the filename [default: false]
  --norecurse, -n        don't detect and recurse into subdirectories (disabled when autocomplete is disabled) [default: false]
  --stabilise, -s        attempt to get coherent autocomplete results from an unstable server (generates more requests) [default: false]
  --patience LEVEL, -p LEVEL
                         patience level when determining vulnerability (0 = patient; 1 = very patient) [default: 0]
  --characters CHARACTERS, -C CHARACTERS
                         filename characters to enumerate [default: JFKGOTMYVHSPCANDXLRWEBQUIZ8549176320-_()&'!#$%@^{}~]
  --autocomplete mode, -a mode
                         autocomplete detection mode (auto = autoselect; method = HTTP method magic; status = HTTP status; distance = Levenshtein distance; none = disable) [default: auto]
  --isvuln, -V           bail after determining whether the service is vulnerable [default: false]
  --help, -h             display this help and exit
  --version              display version and exit
```

## Utility

The shortscan project includes a utility named `shortutil` which can be used to perform various short filename operations and to make custom rainbow tables for use with the tool.

### Examples

You can create a rainbow table from an existing wordlist like this:

```
shortutil wordlist input.txt > output.rainbow
```

To generate a one-off checksum for a file:

```
shortutil checksum index.html
```

### Usage

Run `shortutil <command> --help` for a definiteive list of options for each command.

```
Shortutil v0.3 · a short filename utility by bitquark
Usage: main <command> [<args>]

Options:
  --help, -h             display this help and exit

Commands:
  wordlist               add hashes to a wordlist for use with, for example, shortscan
  checksum               generate a one-off checksum for the given filename
```

## Wordlist

A custom wordlist was built for shortscan. For full details see [pkg/shortscan/resources/README.md](pkg/shortscan/resources/README.md)

## Credit

Original IIS short filename [research](https://soroush.secproject.com/downloadable/microsoft_iis_tilde_character_vulnerability_feature.pdf) by Soroush Dalili.

Additional research and this project by [bitquark](https://github.com/bitquark).
