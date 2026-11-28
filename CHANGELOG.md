# Changelog

## Unreleased

- Add optional `--fill-unknown CODE` to both converters: addresses without a
  country receive `CODE` (for example `O1` or `EU`) instead of ID 0.
- Exclude private and special-purpose networks from filling through the
  configurable `FILL_EXCLUDE_DEFAULT` list, `--fill-exclude CIDR`, and
  `--no-default-excludes`.
- Record fill settings and counts in the build reports.
- Exclude loopback (`127.0.0.0/8`, and its IPv4-mapped and IPv4-compatible
  IPv6 forms) from filling by default.
- Add `--keep-downloaded-archive` to keep the downloaded archive under `tmp/`.
- IPv4 converter 1.0.3, IPv6 converter 1.0.1.
- Add the standalone IPv6 Country converter alongside the IPv4 converter.
- Include IPv6 tests and its validation report.
- Document both converters, their output files, and reader requirements.
- Ignore generated IPv4 and IPv6 outputs and local configuration.

## 1.0.2.1

- Keep the date-based default build directory.
- Place DAT files in the build directory and intermediate files and the build
  report in its `tmp/` subdirectory.
- Apply the same layout to explicit output directories and `--dat-only` builds.

## 1.0.2

- Add an explanation of country-selection priorities after successful builds.
- Use English throughout source comments, CLI messages, tests, and documentation.
- Set the default build name to `GeoIP-Customname` and use generic examples.
- Add a repository ignore file for generated output and local configuration.

## 1.0.1

- Support license-key-only downloads through the legacy endpoint.
- Make account-based HTTP Basic Authentication optional.
- Accept the license key and optional build name as positional arguments.
- Add download and command-line regression tests.

## 1.0.0

- Implement IPv4 Country MMDB to Legacy DAT conversion using Python 3.
- Support registered-country-first and geographic-country-first outputs.
- Add offline MMDB/archive input, text/CSV exports, and build metadata.
