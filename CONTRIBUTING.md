# Contributing

Keep work in small, reviewable commits and use a separate branch for changes. Preserve existing behavior and the Tizen 3.0 compatibility target. Run `npm test` and, for playback changes, `npm run test:integration` (known gaps are documented). Test on hardware before marking a build stable. Update the runtime allowlist and manifest when adding production files.

Do not edit signing credentials into the source. Never commit a populated local config or generated WGT. Use fictional offline fixtures and authorized test media. Do not include real account IDs, device identifiers, login codes or raw stream URLs in issues.

Describe changes, test results, hardware limitations and rollback instructions in each pull request. Confirm rights before introducing external code or artwork.
