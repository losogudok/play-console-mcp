# Release summaries returning HTTP 204

Verified on 2026-12-11, approximately 11:07-11:09 UTC, for `com.freeman.app`.

The Open testing release-summary request returned HTTP 204 with no body. This was
reproduced outside the MCP using Python requests and curl. It was not a general
authentication, OAuth scope, JSON parsing, or endpoint-routing failure.

## Differential checks

All valid-token checks used the same service account. No release or track changes
were committed during these probes. [Sanitized response records](release-summary-no-content-evidence.json)
include HTTP statuses, response sizes, and returned release summaries.

| Request | HTTP | Result |
| --- | --- | --- |
| `tracks/internal/releases` | 200 | Release 30 (0.0.3), lifecycle `PUBLISHED` |
| `tracks/alpha/releases` | 200 | Release 30 (0.0.3), lifecycle `PUBLISHED` |
| `tracks/beta/releases` | 204 | No response body |
| `tracks/production/releases` | 204 | No response body; production had no configured release |
| Nonexistent track | 404 | `Track not found` |
| Nonexistent package | 404 | `Package not found` |
| Beta with no token or invalid token | 401 | `UNAUTHENTICATED` |
| Beta using curl, `alt=json`, and only the androidpublisher OAuth scope | 204 | No response body |

The configured beta track contained release 40 (0.9.0) with rollout status
`completed`. The owner's Play Console screenshots showed that release as
`Superseded by another release`, and Publishing overview identified the pending
review as `Open testing > Track status > Resume track`. Managed publishing was off.

These observations distinguish a release-summary response from the desired track
configuration and from review of a track-status change. Google returned published
release summaries for internal and closed testing, but no summaries for open
testing while its resumption was pending. A track's pending resumption is not a
release lifecycle value that the release-summary endpoint can report.

The [official release-summary method](https://developers.google.com/android-publisher/api-ref/rest/v3/applications.tracks.releases/list)
excludes obsolete releases. That filtering is consistent with the superseded
release shown in Console being absent from the beta summary. Google's documentation
does not specify its internal filtering decision for this release or promise that
HTTP 204 specifically means a track is paused. Do not infer either a rejection or
an exact release review state from a no-content response.

## Client behavior

Handle HTTP 204 from `list_releases` as a successful response with no returned
summaries. Preserve the HTTP status and explain that release review status was not
provided. Do not equate an empty summary with the absence of an uploaded or
configured release, and do not infer `IN_REVIEW` or `PUBLISHED` from `completed`.

An empty HTTP 200 remains an unexpected response. Authentication errors, missing
resources, and nonempty malformed JSON remain errors.

One probe received HTTP 403 with `Listing releases quota exceeded.` This was a
separate rate-limit response, after the earlier HTTP 204 results. Requests were
not retried in a loop; quota thresholds were not inferred from that observation.
