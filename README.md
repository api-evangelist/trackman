# TrackMan

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

TrackMan A/S is a Danish sports-technology company (headquartered in Vedbaek, Denmark) that builds Doppler radar and optically tracked launch monitors, simulator software, and data platforms for golf, baseball, football, and US football. Its hardware lineage includes the TrackMan 4 outdoor/indoor launch monitor, TrackMan iO indoor launch monitor, the V3 stadium ball-tracking system used by every Major League Baseball club, and the portable B1 baseball launch monitor. On the software side TrackMan operates TrackMan Range (a connected driving-range platform), Virtual Golf 3 (the simulator rendering and gameplay engine), the TrackMan Golf App for performance and social play, TrackMan 360 for golf-club business operations, and a cloud data platform that aggregates measurements across products. TrackMan exposes several developer-facing surfaces — a TrackMan Cloud GraphQL API at api.golf.trackman.com/graphql for tournaments and facility data, the TrackMan Range REST API at docs.trackmanrange.com for range/bay/session integration, a device-local TM4 WebSocket protocol for receiving live shot measurements over LAN/UPnP from a TrackMan 4 unit, and the TrackMan Baseball Data API (Swagger-documented, OAuth-client + username/password) for ingesting V3 stadium and B1 portable measurements and media. The TrackMan public GitHub organization hosts internal Unity tooling rather than client SDKs, and most developer access is partner-gated through TrackMan Sports Solutions or the Golf B2B program. The commercial model is hardware sales plus tiered software subscriptions (TrackMan Range, TrackMan 360, V3 Cloud) sold direct to teams, leagues, ranges, and consumers.

**Areas:** Sports · Sports Technology · Golf · Baseball · Football · Tennis · Launch Monitor · Doppler Radar · Ball Tracking · Simulator · Driving Range · Player Development

## TrackMan on APIs.io

Everything profiled for TrackMan is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/trackman/](https://apis.io/providers/trackman/)** — or go straight to one of the APIs or properties below.

### APIs (75)

- [TrackMan Range API](https://apis.io/apis/trackman/trackman-range-api/) — REST API for TrackMan Range platform providing range, bay, and session integration.
- [TrackMan Account API](https://apis.io/apis/trackman/trackman-account-api/) — The Account API from TrackMan, for account.
- [TrackMan Activities API](https://apis.io/apis/trackman/trackman-activities-api/) — The Activities API from TrackMan, for activities.
- [TrackMan Activities Admin API](https://apis.io/apis/trackman/trackman-activitiesadmin-api/) — The ActivitiesAdmin API from TrackMan, for activitiesadmin.
- [TrackMan App Configuration API](https://apis.io/apis/trackman/trackman-appconfiguration-api/) — The AppConfiguration API from TrackMan, for appconfiguration.
- [TrackMan Application Layouts API](https://apis.io/apis/trackman/trackman-applicationlayouts-api/) — The ApplicationLayouts API from TrackMan, for applicationlayouts.
- [TrackMan Applications API](https://apis.io/apis/trackman/trackman-applications-api/) — The Applications API from TrackMan, for applications.
- [TrackMan App Properties API](https://apis.io/apis/trackman/trackman-appproperties-api/) — The AppProperties API from TrackMan, for appproperties.
- [TrackMan Backup API](https://apis.io/apis/trackman/trackman-backup-api/) — The Backup API from TrackMan, for backup.
- [TrackMan Booking Bays API](https://apis.io/apis/trackman/trackman-bookingbays-api/) — The BookingBays API from TrackMan, for bookingbays.
- [TrackMan Booking Locations API](https://apis.io/apis/trackman/trackman-bookinglocations-api/) — The BookingLocations API from TrackMan, for bookinglocations.
- [TrackMan Bookings API](https://apis.io/apis/trackman/trackman-bookings-api/) — The Bookings API from TrackMan, for bookings.
- [TrackMan Cache Admin API](https://apis.io/apis/trackman/trackman-cacheadmin-api/) — The CacheAdmin API from TrackMan, for cacheadmin.
- [TrackMan CloudAPI API](https://apis.io/apis/trackman/trackman-cloudapi-api-api/) — The CloudAPI Api API from TrackMan, for cloudapi api.
- [TrackMan Clubs API](https://apis.io/apis/trackman/trackman-clubs-api/) — The Clubs API from TrackMan, for clubs.
- [TrackMan Course Forge API](https://apis.io/apis/trackman/trackman-courseforge-api/) — The CourseForge API from TrackMan, for courseforge.
- [TrackMan Course Metadata API](https://apis.io/apis/trackman/trackman-coursemetadata-api/) — The CourseMetadata API from TrackMan, for coursemetadata.
- [TrackMan Course Metadata Admin API](https://apis.io/apis/trackman/trackman-coursemetadataadmin-api/) — The CourseMetadataAdmin API from TrackMan, for coursemetadataadmin.
- [TrackMan EQM Tag API](https://apis.io/apis/trackman/trackman-eqmtag-api/) — The EQMTag API from TrackMan, for eqmtag.
- [TrackMan Equipment API](https://apis.io/apis/trackman/trackman-equipment-api/) — The Equipment API from TrackMan, for equipment.
- [TrackMan Facility API](https://apis.io/apis/trackman/trackman-facility-api/) — The Facility API from TrackMan, for facility.
- [TrackMan Facility Partners API](https://apis.io/apis/trackman/trackman-facilitypartners-api/) — The FacilityPartners API from TrackMan, for facilitypartners.
- [TrackMan File API](https://apis.io/apis/trackman/trackman-file-api/) — The File API from TrackMan, for file.
- [TrackMan Friendships API](https://apis.io/apis/trackman/trackman-friendships-api/) — The Friendships API from TrackMan, for friendships.
- [TrackMan Hcp API](https://apis.io/apis/trackman/trackman-hcp-api/) — The Hcp API from TrackMan, for hcp.
- [TrackMan Health API](https://apis.io/apis/trackman/trackman-health-api/) — The Health API from TrackMan, for health.
- [TrackMan Heartbeats API](https://apis.io/apis/trackman/trackman-heartbeats-api/) — The Heartbeats API from TrackMan, for heartbeats.
- [TrackMan Kiosk Apps API](https://apis.io/apis/trackman/trackman-kioskapps-api/) — The KioskApps API from TrackMan, for kioskapps.
- [TrackMan Layouts API](https://apis.io/apis/trackman/trackman-layouts-api/) — The Layouts API from TrackMan, for layouts.
- [TrackMan Leaderboard API](https://apis.io/apis/trackman/trackman-leaderboard-api/) — The Leaderboard API from TrackMan, for leaderboard.
- [TrackMan League API](https://apis.io/apis/trackman/trackman-league-api/) — The League API from TrackMan, for league.
- [TrackMan License API](https://apis.io/apis/trackman/trackman-license-api/) — The License API from TrackMan, for license.
- [TrackMan License Resource API](https://apis.io/apis/trackman/trackman-licenseresource-api/) — The LicenseResource API from TrackMan, for licenseresource.
- [TrackMan Locations Hardware API](https://apis.io/apis/trackman/trackman-locationshardware-api/) — The LocationsHardware API from TrackMan, for locationshardware.
- [TrackMan Locize API](https://apis.io/apis/trackman/trackman-locize-api/) — The Locize API from TrackMan, for locize.
- [TrackMan Lucra API](https://apis.io/apis/trackman/trackman-lucra-api/) — The Lucra API from TrackMan, for lucra.
- [TrackMan Mailchimp Webhook API](https://apis.io/apis/trackman/trackman-mailchimpwebhook-api/) — The MailchimpWebhook API from TrackMan, for mailchimpwebhook.
- [TrackMan Memberships API](https://apis.io/apis/trackman/trackman-memberships-api/) — The Memberships API from TrackMan, for memberships.
- [TrackMan Model Swing API](https://apis.io/apis/trackman/trackman-modelswing-api/) — The ModelSwing API from TrackMan, for modelswing.
- [TrackMan Net Notification API](https://apis.io/apis/trackman/trackman-netnotification-api/) — The NetNotification API from TrackMan, for netnotification.
- [TrackMan Partners API](https://apis.io/apis/trackman/trackman-partners-api/) — The Partners API from TrackMan, for partners.
- [TrackMan Performance Test Resources API](https://apis.io/apis/trackman/trackman-performancetestresources-api/) — The PerformanceTestResources API from TrackMan, for performancetestresources.
- [TrackMan Person Data API](https://apis.io/apis/trackman/trackman-persondata-api/) — The PersonData API from TrackMan, for persondata.
- [TrackMan Pin Code API](https://apis.io/apis/trackman/trackman-pincode-api/) — The PinCode API from TrackMan, for pincode.
- [TrackMan Planned Round Resources API](https://apis.io/apis/trackman/trackman-plannedroundresources-api/) — The PlannedRoundResources API from TrackMan, for plannedroundresources.
- [TrackMan Player Activities Admin API](https://apis.io/apis/trackman/trackman-playeractivitiesadmin-api/) — The PlayerActivitiesAdmin API from TrackMan, for playeractivitiesadmin.
- [TrackMan Player Activity Resources API](https://apis.io/apis/trackman/trackman-playeractivityresources-api/) — The PlayerActivityResources API from TrackMan, for playeractivityresources.
- [TrackMan Pro App API](https://apis.io/apis/trackman/trackman-proapp-api/) — The ProApp API from TrackMan, for proapp.
- [TrackMan Products API](https://apis.io/apis/trackman/trackman-products-api/) — The Products API from TrackMan, for products.
- [TrackMan Recorded Hole API](https://apis.io/apis/trackman/trackman-recordedhole-api/) — The RecordedHole API from TrackMan, for recordedhole.
- [TrackMan Redirect API](https://apis.io/apis/trackman/trackman-redirect-api/) — The Redirect API from TrackMan, for redirect.
- [TrackMan Remote API](https://apis.io/apis/trackman/trackman-remote-api/) — The Remote API from TrackMan, for remote.
- [TrackMan Scorecard Admin API](https://apis.io/apis/trackman/trackman-scorecardadmin-api/) — The ScorecardAdmin API from TrackMan, for scorecardadmin.
- [TrackMan Scorecards API](https://apis.io/apis/trackman/trackman-scorecards-api/) — The Scorecards API from TrackMan, for scorecards.
- [TrackMan Service Bus Admin API](https://apis.io/apis/trackman/trackman-servicebusadmin-api/) — The ServiceBusAdmin API from TrackMan, for servicebusadmin.
- [TrackMan Signal R API](https://apis.io/apis/trackman/trackman-signalr-api/) — The SignalR API from TrackMan, for signalr.
- [TrackMan Sites API](https://apis.io/apis/trackman/trackman-sites-api/) — The Sites API from TrackMan, for sites.
- [TrackMan Sites Calculations API](https://apis.io/apis/trackman/trackman-sitescalculations-api/) — The SitesCalculations API from TrackMan, for sitescalculations.
- [TrackMan Site Users API](https://apis.io/apis/trackman/trackman-siteusers-api/) — The SiteUsers API from TrackMan, for siteusers.
- [TrackMan Strokes API](https://apis.io/apis/trackman/trackman-strokes-api/) — The Strokes API from TrackMan, for strokes.
- [TrackMan System API](https://apis.io/apis/trackman/trackman-system-api/) — The System API from TrackMan, for system.
- [TrackMan Tournament API](https://apis.io/apis/trackman/trackman-tournament-api/) — The Tournament API from TrackMan, for tournament.
- [TrackMan Tournament Admin API](https://apis.io/apis/trackman/trackman-tournamentadmin-api/) — The TournamentAdmin API from TrackMan, for tournamentadmin.
- [TrackMan Tournament Invitation API](https://apis.io/apis/trackman/trackman-tournamentinvitation-api/) — The TournamentInvitation API from TrackMan, for tournamentinvitation.
- [TrackMan Tournament Resources API](https://apis.io/apis/trackman/trackman-tournamentresources-api/) — The TournamentResources API from TrackMan, for tournamentresources.
- [TrackMan Track Man Product Admin API](https://apis.io/apis/trackman/trackman-trackmanproductadmin-api/) — The TrackManProductAdmin API from TrackMan, for trackmanproductadmin.
- [TrackMan Utility API](https://apis.io/apis/trackman/trackman-utility-api/) — The Utility API from TrackMan, for utility.
- [TrackMan Virtual Golf API](https://apis.io/apis/trackman/trackman-virtualgolf-api/) — The VirtualGolf API from TrackMan, for virtualgolf.
- [TrackMan Virtual Golf Course Performance API](https://apis.io/apis/trackman/trackman-virtualgolfcourseperformance-api/) — The VirtualGolfCoursePerformance API from TrackMan, for virtualgolfcourseperformance.
- [TrackMan Virtual Golf Range Courses API](https://apis.io/apis/trackman/trackman-virtualgolfrangecourses-api/) — The VirtualGolfRangeCourses API from TrackMan, for virtualgolfrangecourses.
- [TrackMan Virtual Golf Range Courses Configuration API](https://apis.io/apis/trackman/trackman-virtualgolfrangecoursesconfiguration-api/) — The VirtualGolfRangeCoursesConfiguration API from TrackMan, for virtualgolfrangecoursesconfiguration.
- [TrackMan Well Known File API](https://apis.io/apis/trackman/trackman-wellknownfile-api/) — The WellKnownFile API from TrackMan, for wellknownfile.
- [TrackMan Workflow Definitions API](https://apis.io/apis/trackman/trackman-workflowdefinitions-api/) — The WorkflowDefinitions API from TrackMan, for workflowdefinitions.
- [TrackMan Payment Service API](https://apis.io/apis/trackman/trackman-payment-service-api/) — The Payment Service API from TrackMan, for payment service.
- [TrackMan Workflow Instances API](https://apis.io/apis/trackman/trackman-workflow-instances-api/) — The Workflow Instances API from TrackMan, for workflow instances.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [TrackMan Agentic Access](https://apis.io/agentic-access/trackman/trackman-agentic-access/)

#### JSON Schema (118)

The data models the API reads and writes.

- [CloudApi.Persistence.Activities.ProcessDeadLetterQueueMessagesRequest](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-activities-process-dead-letter-queue-messages-request/)
- [CloudApi.Persistence.Activities.ReprocessActivitiesRequest](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-activities-reprocess-activities-request/)
- [CloudApi.Persistence.ApplicationLayout.Models.ApplicationLayout](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-application-layout-models-application-layout/)
- [CloudApi.Persistence.ApplicationLayout.Models.ApplicationLayoutModel](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-application-layout-models-application-layout-model/)
- [CloudApi.Persistence.ApplicationProperties.Models.ApplicationPropertyResponse](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-application-properties-models-application-property-response/)
- [CloudApi.Persistence.EQMTag.GetEQMTagsRequest](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-eqmtag-get-eqmtags-request/)
- [CloudApi.Persistence.EQMTag.UpdateEqmTagsRequest](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-eqmtag-update-eqm-tags-request/)
- [CloudApi.Persistence.Equipment.Club](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-equipment-club/)
- [CloudApi.Persistence.Equipment.Requests.CreateClubRequest](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-equipment-requests-create-club-request/)
- [CloudApi.Persistence.FacilityManagement.Locations.Hardware.Models.LocationsHardware](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-facility-management-locations-hardware-models-locations-hardware/)
- [CloudApi.Persistence.FacilityManagement.Locations.Hardware.Models.Requests.CreateLocationsHardwareRequest](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-facility-management-locations-hardware-models-requests-create-locations-hardware-request/)
- [CloudApi.Persistence.FacilityManagement.Locations.Location](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-facility-management-locations-location/)
- [CloudApi.Persistence.FacilityManagement.Partners.FacilityPartnerInfo](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-facility-management-partners-facility-partner-info/)
- [CloudApi.Persistence.FacilityManagement.Scorecard.VirtualGolf2.UpdatedScorecard](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-facility-management-scorecard-virtual-golf2-updated-scorecard/)
- [CloudApi.Persistence.FacilityManagement.VirtualGolf.Hcp.HcpRecord](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-facility-management-virtual-golf-hcp-hcp-record/)
- [CloudApi.Persistence.FacilityManagement.VirtualGolf.Hcp.UpdatePlayerHcpCommandResult](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-facility-management-virtual-golf-hcp-update-player-hcp-command-result/)
- [CloudApi.Persistence.FacilityManagement.VirtualGolf.Hcp.UpdateScorecardsHcpCommandResult](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-facility-management-virtual-golf-hcp-update-scorecards-hcp-command-result/)
- [CloudApi.Persistence.FacilityManagement.VirtualGolf.Layouts.Layout](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-facility-management-virtual-golf-layouts-layout/)
- [CloudApi.Persistence.FacilityManagement.WebHooks.WebHook](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-facility-management-web-hooks-web-hook/)
- [CloudApi.Persistence.Leagues.Leaderboards.UpdateLeagueEventLeaderboardsResult](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-leagues-leaderboards-update-league-event-leaderboards-result/)
- [CloudApi.Persistence.Licenses.CourseResourceData](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-licenses-course-resource-data/)
- [CloudApi.Persistence.Licenses.Models.BulkCreateLicensesRequest](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-licenses-models-bulk-create-licenses-request/)
- [CloudApi.Persistence.Licenses.Models.CreateLicenseRequest](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-licenses-models-create-license-request/)
- [CloudApi.Persistence.Licenses.Models.NavisionUpdateLicenseRequest](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-licenses-models-navision-update-license-request/)
- [CloudApi.Persistence.Licenses.Models.ProductInfoRequest](https://apis.io/schemas/trackman/trackman-cloud-api-persistence-licenses-models-product-info-request/)
- …and 93 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Trackman Context](https://apis.io/jsonld/trackman/trackman-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [TrackMan API Rules](https://apis.io/rules/trackman/trackman-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [TrackMan Domain Security](https://apis.io/security/trackman/trackman-domain-security/)
- [TrackMan Vulnerability Disclosure](https://apis.io/security/trackman/trackman-vulnerability-disclosure/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.trackman.com)
- [Documentation](https://tm-docs-dev.trackmangolfdev.com/)
- [Getting started](https://www.trackman.com/golf/range/getting-started)
- [Support](https://trackmangolf.com/support)
- [Blog](https://www.trackman.com/blog)
- [Terms of service](https://www.trackman.com/legal/terms-and-conditions)
- [Privacy policy](https://www.trackman.com/legal/privacy-policy)
- [GitHub](https://github.com/TrackMan)

## API Evangelist rating

**Kin Score 14.4** — emerging · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 57.1 |
| Contract quality | 0.0 |
| Contract governance | 0.0 |
| Operational transparency | 14.3 |
| Developer ergonomics | 26.2 |
| Access clarity | 10.6 |

**Agent readiness 0.0** — human-only

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | — |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | — |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 11.8** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/trackman/](https://apis.io/providers/trackman/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for TrackMan: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/trackman/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
