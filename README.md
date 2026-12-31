# Equipment Maintenance Decision System — Public Releases

This public repository contains only verified, portable installation archives
and SHA-256 checksums. The application source repository remains private.

## Current release: poc-v2.16.69

[Download poc-v2.16.69](https://github.com/dddabtc/equip-maint-ai-releases/releases/tag/poc-v2.16.69)

A historical case whose diagnosis field does not describe a fault is no longer
used as a diagnosis of the current equipment; the case itself is still listed.
Diagnosis requests for centrifugal pumps (`pump/centrifugal`,
`centrifugal_pump`) are accepted as ordinary pumps with an unverified
structure. An expert-review task can carry a `priority` number from 0 to
1000000; larger numbers run first. When a single velocity-spectrum peak,
converted to an effective value, is already above every velocity alarm limit
of the same measuring point, the program prints a second fixed sentence under
the stop-the-machine notice: check for a mechanical fault even if the overall
value or the measurement is in doubt. In the JSON it is
`expert_assessment.spectrum_notice`; older opinions carry it when read again.
If the last review round leaves only comments that name no hazard but mention
a safety topic, one more revision and review is run; the safety rules
themselves are not relaxed. Empty fields the program does not know are dropped
instead of failing the task, and a draft that fails the program checks can be
rewritten twice per round instead of once.

Finish pending expert tasks and back up the runtime data and configuration
before upgrading. The prompt version changed, so expert tasks started on an
older version cannot be resumed. Choose the archive for your operating system
and processor, and verify it with the matching `.sha256` file or `SHA256SUMS.txt`.

## 2.16.68

[Download poc-v2.16.68](https://github.com/dddabtc/equip-maint-ai-releases/releases/tag/poc-v2.16.68)

From the second round on, the expert-review check receives the previous
round's draft and comments, first confirms that earlier problems were fixed,
then compares the changed items. Minor wording issues, problems that were
already in the earlier draft but not raised, safety checks that name no
hazard, and case reasons that write an unknown dimension as "different" no
longer block publication; unblocked comments are listed in a review note. Any
concrete hazard, and any comment that contradicts the evidence, still blocks.
The default is now at most 5 review rounds, 60 model calls and 3000 seconds
per task; systems that already saved their settings must change these three
values by hand. If the last round still has blocking comments but none is a
hazard or contradicts the evidence, the opinion is published with the open
gaps stated at the top. Every expert opinion now starts with a fixed
sentence, printed by the program rather than written by the model: if smoke,
fire, a severe leak, or a rapid rise in temperature or current is found,
stop the machine immediately according to the site procedure without waiting
for a permit or approval. In the JSON it is `expert_assessment.safety_notice`;
older opinions carry it when read again. A failed call to the monthly-plan
MiniMax-M4 endpoint is resent once after 30 seconds. Known limits: only six
real-task trials were run (three published), so no pass rate is claimed; do
not roll back directly to 2.16.67 after an opinion with open gaps has been
published, because the older version prints gaps as "no effect on the
conclusion".

Finish pending expert tasks and back up the runtime data and configuration
before upgrading. The prompt version changed, so expert tasks started on an
older version cannot be resumed. Choose the archive for your operating system
and processor, and verify it with the matching `.sha256` file or `SHA256SUMS.txt`.

## 2.16.67

[Download poc-v2.16.67](https://github.com/dddabtc/equip-maint-ai-releases/releases/tag/poc-v2.16.67)

Expert review can use MiniMax-M4 for drafting and review, at its default low
reasoning effort. The Chinese safety check on expert drafts no longer rejects a
small set of fixed, harmless observation sentences as live actions; all other
decisions are unchanged. The whole-report review now separates blocking issues
from minor ones: any safety failure still blocks publication, while minor
wording issues are published with a review note appended. A plan-quota gate
queues new expert reviews when five-hour usage reaches 60% or weekly usage
reaches 70%, and ends them if they have not started after 24 hours. Duplicate
reviews for the same equipment are skipped. Known limits: a revised draft can
still drop correct content from the previous draft, and the replay sample of
historical tasks is too small to give a pass rate.

Finish pending expert tasks and back up the runtime data and configuration
before upgrading. The prompt version changed, so expert tasks started on an
older version cannot be resumed. Choose the archive for your operating system
and processor, and verify it with the matching `.sha256` file or `SHA256SUMS.txt`.

## 2.16.66

[Download poc-v2.16.66](https://github.com/dddabtc/equip-maint-ai-releases/releases/tag/poc-v2.16.66)

When a reader may use a knowledge space but not view it, inspection advice,
handling actions, safety notices, and published expert-opinion text in a
diagnosis result are no longer emptied or cut short. Source excerpts and the
original files stay hidden under the same permissions. Nodes in the provenance
tree that are computed by the system are no longer blanked either. Reports
saved earlier do not need to be rebuilt. One known gap remains: the top-level
safety_alerts field of the old report format is not permission-projected and
can still be empty for such readers; the current web pages, Word export, and
the other systems do not read it.

Finish pending expert tasks and back up the runtime data and configuration
before upgrading. Choose the archive for your operating system and processor,
and verify it with the matching `.sha256` file or `SHA256SUMS.txt`.

## 2.16.65

[Download poc-v2.16.65](https://github.com/dddabtc/equip-maint-ai-releases/releases/tag/poc-v2.16.65)

For Word citations without a saved location, the preview checks readable
headers, footers, notes, and comments for duplicate matches. It jumps to a paragraph or table only if
the quoted text occurs once and the match is in the body. Diagnosis detail
pages now reuse previously checked knowledge versions where possible. Source
access is still checked against current permissions.

Finish pending expert tasks and back up the runtime data and configuration
before upgrading. Choose the archive for your operating system and processor,
and verify it with the matching `.sha256` file or `SHA256SUMS.txt`.

## 2.16.64

[Download poc-v2.16.64](https://github.com/dddabtc/equip-maint-ai-releases/releases/tag/poc-v2.16.64)

Evidence previews use the saved page or paragraph when available. For older
citations, the preview can find a unique match for the quoted text in the
registered original. Word documents with headers, footers, or similar content
use only their saved positions. The page reports when the location is unavailable.
Field notes entered during upload are labeled separately from text in the
attachment. Reading old reports does not rewrite them.

## 2.16.63

[Download poc-v2.16.63](https://github.com/dddabtc/equip-maint-ai-releases/releases/tag/poc-v2.16.63)

Open a registered original from an evidence citation in a diagnosis or a
published expert review. The preview can jump to the cited PDF page, Word
paragraph or table cell, or Excel worksheet and row. Readers with source
access can download the original after the application verifies its file hash.
Some report fields may still contain excerpts from restricted files.

## 2.16.62

[Download poc-v2.16.62](https://github.com/dddabtc/equip-maint-ai-releases/releases/tag/poc-v2.16.62)

The Knowledge Graph Workbench loads graph data while the drawing script
downloads. One response includes the graph, type labels, and the matching
saved layout. The diagnosis page includes the signed-in account's form
options on opening.

## 2.16.61

[Download poc-v2.16.61](https://github.com/dddabtc/equip-maint-ai-releases/releases/tag/poc-v2.16.61)

The diagnosis form loads options for the current selection first. Organization
permissions are checked before a diagnosis can be moved to Deleted, restored,
or permanently deleted.

The Knowledge Graph Workbench shows up to 120 entities on opening. Set the
limit to 1000 to see the full layout saved in the previous default view.
The knowledge-instance list updates its highlight and checkboxes when you
return from the graph view.

Upload cards support adding missing procedure source details, transcribing
images, and retrying an individual failed extraction fragment. Extraction
finishes normally when a historical case has only very short fragments.
The installation package test checks that the first automatic backup has finished before
checking the manual backup.

## Earlier changes

The knowledge overview card is titled “Knowledge Graph Workbench” in Chinese.
The card uses the existing space-selection rules.

Relation property settings validate the fields shown for the current selection.
Opening the graph workbench directly selects a knowledge space the account can
view. The thermal power overview keeps the current thermal power space when
opening its workbench.

In a read-only space, the Neo4j sync button is disabled as soon as the page opens.
The copy link selects the space you are viewing. The workbench heading and
ontology button match the open space. Cancel and close dismiss the new entity,
new relation, and property settings dialogs. The edit relation form fits narrow
screens.

Expert drafting stops when the model output is truncated and shows the reason
on the diagnosis detail page. A format correction request identifies the fields
that failed validation. Finish pending expert reviews before upgrading.

When you move a diagnosis to Deleted or permanently delete it, the application
looks up references by diagnosis ID. It also indexes references in legacy
diagnosis files at startup.

Diagnosis detail pages load faster. Each request reads the selected diagnosis
and its expert review records, and reuses the report and permission checks
needed by that page.

The administration page makes fewer repeated queries for organizations,
knowledge spaces, and diagnosis options. The knowledge graph checks draft
records using a database index. The application creates the index on startup
after an upgrade.

The home page reads the selected page of diagnosis cards first and loads
filter choices in batches. Background jobs and the knowledge graph make
fewer repeated reads. On the first start after an upgrade, the application
rebuilds its home-page query data.

The knowledge-instance page includes an authorized space selector.
Identical alarm retries after a timeout reuse their diagnosis tasks.
The graph header also fits narrow mobile screens with long knowledge versions.
Bulk candidate review automatically splits selections larger than 100, shows
confirmed progress, and preserves pending selections after a partial failure.
Accepting candidates adds them to drafts; it does not publish knowledge.
Existing duplicate records are not automatically deleted. It also retains the
database backup reliability fixes for
[issue #1](https://github.com/dddabtc/equip-maint-ai-releases/issues/1).
Failed automatic backups now respect the configured interval, release SQLite
handles, clean up owned temporary files, and check available disk space.
After five consecutive failures, fix the cause and complete one manual backup
to resume automatic backups.

Before upgrading, stop the old application and preserve your existing runtime
data, configuration, and backups. Do not overwrite site data with demonstration
data. Native Windows tests are not a field certification for Windows Server 2016
or third-party antivirus compatibility.

Download the archive matching your operating system and CPU architecture from
the **Releases** page. Each archive is self-contained: unpack it into a writable
directory and run the included launcher. No Python or dependency installation
is required.

## Available platforms

- Windows x64
- Windows ARM64
- macOS x64 (Intel)
- macOS ARM64 (Apple silicon)
- Linux x64
- Linux ARM64

Verify the downloaded archive with its adjacent `.sha256` file or the combined
`SHA256SUMS.txt` before running it.

The included demonstration knowledge and cases are fictional and contain no
customer-identifying information. They are intended for product evaluation,
not as a substitute for site procedures, equipment manuals, or safety rules.
