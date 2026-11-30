# Verification and publication notes

## Completed

- All three `.pkt` containers were decoded for read-only inspection using the documented Packet Tracer format; authentication tags and decompressed lengths were checked.
- Saved version: `8.2.2.0400` in every file.
- Topology, IPv4 addresses, configured static routes and administration settings were extracted from the saved files.
- Renamed files are byte-for-byte identical to the originals.
- Original-to-new mapping is recorded in each lab README.

## Pending manual review

- Open each file in Packet Tracer and perform its connectivity checks.
- Inspect canvas notes and remove student identifiers or unnecessary personal information before public release.
- Review practice 06 passwords and enable secrets (including startup configuration); replace with unique disposable lab-only credentials if retained. Do not use real or reused passwords. Review any other saved sensitive information.
- Check publication permission for coursework and any third-party content.
- Optionally add screenshots of verified topologies and actual test results. Avoid including personal data or credentials.

No live ping, Telnet login, GUI launch or physical network test was performed here. The repository is suitable for initial private publication; public release is conditional on the privacy review above.

## File integrity

From the repository root on Fedora, run:

```bash
sha256sum -c docs/SHA256SUMS
```

The hashes describe the original archived simulations; if you intentionally modify a file after review, update its hash and corresponding documentation.

Format reference used for read-only inspection: [Packet Tracer binary format specification](https://aacanadaa.github.io/packet-tracer-pkt-format/FORMAT_SPECIFICATION/). No third-party decoder code or extracted raw XML is distributed.
