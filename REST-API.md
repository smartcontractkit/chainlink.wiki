Action | Method | Path | CLI command
--- | --- | --- | ---
Index Job Specs | GET | /v2/specs | `$ chainlink jobspecs`
Create Job Spec | POST | /v2/specs | `$ chainlink create {...}`
Show Job Spec | GET | /v2/specs/:ID | `$ chainlink show $ID`
Show Job Run | GET | /v2/specs/:ID/runs |
Create Job Run | POST | /v2/specs/:ID/runs | `$ chainlink run $ID`
Create Bridge Type | POST | /v2/bridge_types | `$ chainlink bridge {...}`
Show Bridge Types | GET | /v2/bridge_types | `$ chainlink getbridges`
Show Bridge Spec | GET | /v2/bridge_types/:BridgeName | `$ chainlink showbridge $BridgeName`
Backup | GET | /v2/backup | `$ chainlink backup`