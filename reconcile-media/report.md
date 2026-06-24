# reconcile-media CLI output scenarios

| Scenario | Reset | CLI command | Output path | Status | Artifacts |
| --- | --- | --- | --- | --- | --- |
| confirmation-cancel |  | canvas reconcile-media | Pending external media is counted, then interactive confirmation is declined before API upload starts. | passed | [transcript](confirmation-cancel/transcript.txt)<br>[metadata](confirmation-cancel/scenario.json)<br>[screen](confirmation-cancel/screen.png)<br>[interactions](confirmation-cancel/interactions.json) |
| no-local-specs-skip |  | canvas reconcile-media --yes | When no local pages or content templates exist, reconciliation warns and exits without API work. | passed | [transcript](no-local-specs-skip/transcript.txt)<br>[metadata](no-local-specs-skip/scenario.json)<br>[screen](no-local-specs-skip/screen.png) |
| no-unreconciled-media-skip |  | canvas reconcile-media --yes | Local specs exist, but all media props already use local Drupal-style URLs, so reconciliation exits without API work. | passed | [transcript](no-unreconciled-media-skip/transcript.txt)<br>[metadata](no-unreconciled-media-skip/scenario.json)<br>[screen](no-unreconciled-media-skip/screen.png) |
| reconcile-media-help |  | canvas reconcile-media --help | The reconcile-media subcommand prints its usage, description, and API/local options. | passed | [transcript](reconcile-media-help/transcript.txt)<br>[metadata](reconcile-media-help/scenario.json)<br>[screen](reconcile-media-help/screen.png) |
