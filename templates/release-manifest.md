# Release Manifest

One file per release. If the package changes after the OK, the deploy is refused.

```yaml
release: <id>
commit: <sha>
package_sha256: <hash>
destination: <account/service/domain>
previous_live_version: <id>   # rollback target
reversibility: R1 | R2 | R3
reviewers: [<agent>, <agent>]
owner_ok: <timestamp + exact message>
postflight:
  approved_present: true|false
  removed_absent: true|false
  verified_by: [<agent>, <agent>]
```
