# Published code and local research

The owner directs that decomposition `evaluation/` content remain local and
outside Git history (2026-10-06). That folder includes downloaded circuits and
papers, PDK/source material, manifests, generated analyses, dated survey reports
and derived reading views. `testbench-research/` is likewise an ignored local
inquiry workspace, consistent with the existing ignored observatory and
findings directories. Public documentation may retain a concise maintained
interpretation and its limits without importing those artifacts.

Personal `*.ovnote` review sidecars are kept local in the root and standalone
Git checkouts. The experimental decomposition branch contains its own ignore
rules; the parent continues to pin the reviewed decomposition revision. The
composed documentation staging skips sidecars. Ignored local files
remain available to their owner; ignoring them neither deletes them nor changes
access to a separately served filesystem browser.

Public source belongs in owned packages, tests, documentation and small
project-authored examples. Keep synthetic regression fixtures when their
purpose is explicit. Do not blanket-ignore all SPICE, Verilog, JSON or waveform
extensions: an authored fixture can be useful while a downloaded corpus or
real run of the same format belongs outside publication.

## Audit result, 2026-10-06

- No decomposition evaluation file was tracked or found in the locally
  available Git history. No history rewrite was needed for that folder.
- The downloaded research corpus and evidence were untracked. The whole local
  inquiry is now excluded from root Git candidates.
- One Hedloom review sidecar was already tracked and present in one historical
  commit. The local research branch removed it from the index while retaining
  the local file; that removal is proposed in [Hedloom PR #83](https://github.com/smldis/hedloom/pull/83),
  not in the reviewed Hedloom pin. Removing the historical copy would require
  separate history-rewrite coordination.
- The tracked raw-waveform-shaped file in Sidecar Edits is an 18-byte authored
  stale-output fixture used by a cleanup example. It was retained.
- A narrow marker scan found no private-key blocks or GitHub/AWS token-shaped
  values in tracked text. This is a scoped check, not a general credential audit.
- Documentation had links to local evaluation/research evidence. Those links
  are replaced with explicitly local record references and a published
  explanation of the boundary. The evaluation directory is not a docs resource.

## Different publication surfaces

Git ignore rules prevent new untracked files from entering ordinary staging;
they do not remove tracked files or past commits. Child Git repositories require
their own rules. The experimental decomposition branch additionally prunes
`evaluation/` and excludes review sidecars from its source distribution; those
changes remain under review.

Documentation builds and declared example/resources have a separate surface.
Maintain public claims there and check their packaged contents; do not add local
corpora as resources or downloads to repair a broken documentation link.
Workplace netlists/PDKs, raw simulator runs, live farm profiles, credentials,
private endpoints and tool/session logs belong in an explicitly local workspace
when used. Publication of a curated external fixture requires a separate
provenance/publication decision. No live server, remote Git history or hosting
permissions were changed by this audit.
