# Graph Report - grill-docs-unj-soon  (2026-10-01)

## Corpus Check
- Corpus is ~42,832 words - fits in a single context window. You may not need a graph.

## Summary
- 56 nodes · 52 edges · 9 communities (7 shown, 2 thin omitted)
- Extraction: 90% EXTRACTED · 10% INFERRED · 0% AMBIGUOUS · INFERRED: 5 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Registration and Tickets
- Luma Community References
- Luma Event Detail References
- Public UI Design System
- Luma Discovery References
- Luma Landing References
- Workspace Tenancy and Auth
- MVP Delivery Roadmap

## God Nodes (most connected - your core abstractions)
1. `Luma-Inspired Public UI` - 6 edges
2. `Luma Landing Page` - 5 edges
3. `Participant Registration` - 4 edges
4. `AI Summit Barcelona 2026 Community Page` - 4 edges
5. `Luma Event Detail Page` - 4 edges
6. `Tenant Model` - 3 edges
7. `Registration Transaction` - 3 edges
8. `E-Ticket` - 3 edges
9. `Ticket ID Generation` - 3 edges
10. `Workspace Event Management` - 3 edges

## Surprising Connections (you probably didn't know these)
- `Luma Discovery Reference` --rationale_for--> `Luma-Inspired Public UI`  [INFERRED]
  .playwright-mcp/page-2026-09-28T13-13-21-463Z.yml → docs/design.md
- `Luma Calendar Reference` --rationale_for--> `Luma-Inspired Public UI`  [INFERRED]
  .playwright-mcp/page-2026-09-28T13-18-03-522Z.yml → docs/design.md
- `Luma Home Reference` --rationale_for--> `Luma-Inspired Public UI`  [EXTRACTED]
  .playwright-mcp/page-2026-09-28T13-06-39-802Z.yml → docs/design.md
- `Luma Event Detail Reference` --rationale_for--> `Luma-Inspired Public UI`  [EXTRACTED]
  .playwright-mcp/page-2026-09-28T13-19-05-880Z.yml → docs/design.md
- `Platform Architecture Rules` --conceptually_related_to--> `Next.js Fullstack Monolith`  [EXTRACTED]
  AGENTS.md → docs/architecture.md

## Hyperedges (group relationships)
- **MVP Registration and Ticket Flow** — docs_frd_registration_participant_registration, docs_architecture_registration_transaction, docs_frd_quota_dynamic_quota, docs_frd_e_ticket_eticket, docs_frd_e_ticket_ticket_id_generation [EXTRACTED 1.00]
- **Workspace Authorization Boundary** — context_workspace, docs_architecture_tenant_model, docs_frd_organizer_auth_workspace_bootstrap, docs_frd_event_crud_workspace_event_management, docs_frd_registrant_list_registrant_list [EXTRACTED 1.00]
- **Luma Reference Design Flow** — docs_design_luma_inspired_public_ui, docs_stitch_prompts_visual_references, playwright_mcp_page_2026_09_28t13_06_39_802z_luma_home_reference, playwright_mcp_page_2026_09_28t13_19_05_880z_luma_event_detail_reference [EXTRACTED 1.00]
- **Community Event Discovery Flow** — luma_community_event_community_page, luma_community_event_schedule, luma_community_calendar_navigation, luma_community_event_card [EXTRACTED 1.00]
- **Local Event Browsing** — luma_discover_local_events_explorer, luma_discover_regional_filter_tabs, luma_discover_city_event_directory, luma_discover_city_event_counts [EXTRACTED 1.00]
- **Event Information Architecture** — luma_event_detail_event_poster, luma_event_detail_event_metadata, luma_event_detail_registration_status, luma_event_detail_about_event [EXTRACTED 1.00]
- **Hero Conversion Flow** — luma_landing_centered_hero_layout, luma_landing_gradient_headline, luma_landing_primary_event_cta, luma_landing_secondary_discovery_cta [EXTRACTED 1.00]

## Communities (9 total, 2 thin omitted)

### Community 0 - "Registration and Tickets"
Cohesion: 0.22
Nodes (8): Events Schema, QR Check-in, E-Ticket, Ticket ID Generation, Non-Functional Requirements, Dynamic Quota, Registrant List, Participant Registration

### Community 1 - "Luma Community References"
Cohesion: 0.29
Nodes (7): Calendar Navigation, Scheduled Event Card, AI Summit Barcelona 2026 Community Page, Events Schedule, Event Tags, Follow Action, Hero Cover Image

### Community 2 - "Luma Event Detail References"
Cohesion: 0.25
Nodes (7): About Event Content, Luma Event Detail Page, Event Metadata, Event Poster, Host Sidebar, Registration Status Card, Join Waitlist CTA

### Community 3 - "Public UI Design System"
Cohesion: 0.29
Nodes (5): Accessibility Requirements, Luma Home Reference, Luma Discovery Reference, Luma Calendar Reference, Luma Event Detail Reference

### Community 4 - "Luma Discovery References"
Cohesion: 0.29
Nodes (7): City Event Counts, City Event Directory, Discover Events Screen, Footer Navigation, Global Navigation, Local Events Explorer, Regional Filter Tabs

### Community 5 - "Luma Landing References"
Cohesion: 0.40
Nodes (3): Luma Landing Page, Primary Event Creation CTA, Secondary Event Discovery CTA

### Community 6 - "Workspace Tenancy and Auth"
Cohesion: 0.50
Nodes (5): Event Lifecycle, Workspace, Tenant Model, Workspace Event Management, Organizer Auth and Workspace Bootstrap

## Knowledge Gaps
- **23 isolated node(s):** `Event Lifecycle`, `Events Schema`, `Accessibility Requirements`, `Non-Functional Requirements`, `Registrant List` (+18 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 30 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Dynamic Quota` connect `Registration and Tickets` to `Workspace Tenancy and Auth`?**
  _High betweenness centrality (0.030) - this node is a cross-community bridge._
- **Why does `Workspace Event Management` connect `Workspace Tenancy and Auth` to `Registration and Tickets`?**
  _High betweenness centrality (0.029) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Luma-Inspired Public UI` (e.g. with `Luma Discovery Reference` and `Luma Calendar Reference`) actually correct?**
  _`Luma-Inspired Public UI` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Event Lifecycle`, `Events Schema`, `Accessibility Requirements` to the rest of the system?**
  _23 weakly-connected nodes found - possible documentation gaps or missing edges._