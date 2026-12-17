# wijas-ipv6-lint design notes

These design notes explain why wijas-ipv6-lint keeps its ipv6 lint report sorted, small and free of runtime dependencies.

Covers ipv6 lint for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Internationalized domain names are compared in punycode form, so this case is handled explicitly.
