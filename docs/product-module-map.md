# ScoutOS product module map

This map connects the product pipeline to the working Warmbly screens and backend packages. The screens currently run inside the Warmbly web app and share its API, authentication, organization data, and database. These are not yet standalone deployable repositories.

| Product | Existing UI | Existing backend areas | Independent boundary still needed |
| --- | --- | --- | --- |
| ScoutOS | `/app/leads`, `/app/contacts`, `/app/forms` | `leadfinder`, `research`, `leadreview`, `contact`, `contactimport`, `leadsync`, `apollo`, `clay` | Extract the lead discovery app and expose lead/contact records through a versioned API. |
| SequenceOS | `/app/campaigns`, `/app/templates` | `campaign`, `sequence`, `template` | Existing SequenceOS has its own UI and API; connect its lead enrollment and delivery contracts to ScoutOS and InfraOS. |
| TriageOS | `/app/unibox` | `unibox`, `replyclassify`, `bounceclass`, `unsublink` | Extract inbox ownership and event handling; support mailbox/provider credentials independently. |
| InfraOS | `/app/emails`, `/app/emails/domains`, `/app/deliverability`, `/app/placement`, `/app/contacts/suppressions` | `mailboxconnect`, `sendingdomain`, `emailverify`, `warmup`, `warmupramp`, `placement` | Extract sending infrastructure and publish mailbox health, readiness, and pause events. |
| Orchestrator | `/app/automations`, `/app/integrations`, `/app/api-keys`, `/app/audit` | `aiagent`, `aitools`, `integration`, `webhook`, `apikey` | The current automation UI is not the requested single-prompt end-to-end runner. Add a standalone run planner and module adapters. |
| CallOS | `/app/crm/meetings` | meeting features within `crm` and `notification` | WhatsApp reminders, call briefs, transcripts, summaries, and CRM updates are not present in this UI. |
| InsightOS | `/app/analytics`, `/app/reports` | `analytics` | Add booked-call cost and reply-rate attribution by ICP, copy, and mailbox plus experiment feedback. |
| CloseOS | `/app/crm/pipelines`, `/app/crm/deals`, `/app/crm/tasks` | `crm` | Proposal generation, e-sign, Razorpay/UPI invoices, and quiet-deal follow-ups are not present in this UI. |

## UI coverage

Every product name in the sidebar opens an existing Warmbly screen. The Orchestrator entry opens Automations. Some pipeline capabilities are not implemented yet; see the final column above rather than treating those links as completed features.

## Standalone and connected operation

The current screens share Warmbly's session and API. A repository split must keep each product runnable as its own app and give it a documented API base URL, credentials, health check, and local demo mode. Cross-product use should happen over versioned HTTP APIs and signed webhooks, with stable workspace, lead, campaign, mailbox, and event IDs. The shared Warmbly deployment can host all products together, while standalone deployments point each app at its own compatible service.

The split is complete only when each repository has its UI, runnable setup, service/API boundary, health check, and integration contract. Moving these folders alone would not satisfy that requirement because the backend packages use shared Warmbly infrastructure and storage.
