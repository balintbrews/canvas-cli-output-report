# auth CLI output scenarios

| Scenario | Reset | CLI command | Output path | Status | Artifacts |
| --- | --- | --- | --- | --- | --- |
| login-discovery-failure |  | canvas login --site-url http://127.0.0.1:9 | An unreachable site URL fails OAuth discovery and reports network guidance. | passed | [transcript](login-discovery-failure/transcript.txt)<br>[metadata](login-discovery-failure/scenario.json)<br>[screen](login-discovery-failure/screen.png) |
| login-help |  | canvas login --help | The login subcommand prints its usage, description, and OAuth options. | passed | [transcript](login-help/transcript.txt)<br>[metadata](login-help/scenario.json)<br>[screen](login-help/screen.png) |
| logout-help |  | canvas logout --help | The logout subcommand prints its usage, description, and site URL option. | passed | [transcript](logout-help/transcript.txt)<br>[metadata](logout-help/scenario.json)<br>[screen](logout-help/screen.png) |
| logout-success |  | canvas logout --site-url http://example.local | Logout removes credentials for the configured site URL in an isolated config directory. | passed | [transcript](logout-success/transcript.txt)<br>[metadata](logout-success/scenario.json)<br>[screen](logout-success/screen.png) |
