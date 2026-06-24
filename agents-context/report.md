# agents-context CLI output scenarios

| Scenario | Reset | CLI command | Output path | Status | Artifacts |
| --- | --- | --- | --- | --- | --- |
| agents-context-help |  | canvas agents-context --help | The agents-context subcommand prints its usage, description, and API options. | passed | [transcript](agents-context-help/transcript.txt)<br>[metadata](agents-context-help/scenario.json)<br>[screen](agents-context-help/screen.png) |
| network-failure |  | CANVAS_SITE_URL=http://127.0.0.1:9 CANVAS_ACCESS_TOKEN=test-token canvas agents-context | A configured but unreachable site URL reports a network error and exits nonzero. | passed | [transcript](network-failure/transcript.txt)<br>[metadata](network-failure/scenario.json)<br>[screen](network-failure/screen.png) |
