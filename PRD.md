# Product Requirements Document (PRD)
## Nagrik Bodh – Daily Civic Awareness Platform

**Version:** 2.0  | **Project type:** Responsive civic-awareness web application  | **Phase:** 1

## 1. Product overview
Nagrik Bodh helps people understand public information without having to interpret long circulars or scattered portal pages on their own. It presents short, structured explainers, key dates, eligibility notes and direct links to the responsible official source. It is an independent awareness project, not a government website.

## 2. Problem statement
Government notifications and scheme information are spread across portals, press releases and department circulars. Citizens may have difficulty understanding the language, identifying who is affected, finding the right deadline, and distinguishing an official update from an incomplete social-media message.

## 3. Vision and objectives
### Primary objectives
- Explain government rules and schemes in plain language.
- Organise daily civic information by category and department.
- Highlight important dates and action steps.
- Improve transparency by linking each explainer to an official source.

### Secondary objectives
- Encourage awareness of eligible public schemes and services.
- Support civic responsibility and informed participation.
- Reduce dependence on forwarded or unverified information.
- Make public information easier to access on mobile devices.

## 4. Target users and roles
- **Guest visitor:** browses and reads public explainers without creating an account.
- **Registered citizen:** browses, saves and shares explainers.
- **Administrator/content manager:** creates, edits, verifies, schedules and removes content.

## 5. Scope
### Included in Phase 1
- Responsive web interface.
- Daily update feed, search and category filters.
- Categories: Government Schemes; New Rules & Regulations; Tax & Compliance Deadlines; Public Services.
- Explainer pages with Who, What, When and How sections.
- Eligibility, benefits/purpose, deadlines and urgency indicators.
- Official source name and outbound link.
- Guest access, citizen registration/login, saved reading list and sharing.
- Admin dashboard for create, edit, delete, verification and scheduled publishing.
- REST API and MongoDB persistence.

### Excluded from Phase 1
- Native Android/iOS applications.
- Personalised legal, tax or financial advice.
- Direct application submission to government schemes.
- AI chatbot or automatic policy interpretation.
- Paid advisory services.
- Automatic government-feed ingestion or automatic verification.

## 6. Functional requirements
### Citizen experience
1. Visitor can open the homepage and browse current visible updates.
2. Visitor can search by title, summary or department and filter by category.
3. Visitor can open a detailed explainer.
4. Each explainer displays Who / What / When / How, eligibility, benefits, important dates and source reference.
5. Visitor can continue as guest.
6. Registered user can create an account and sign in.
7. User can save or remove an update from the reading list.
8. User can share an update link or copy it where browser sharing is unavailable.

### Administrator experience
1. Admin can sign in using an account assigned the admin role.
2. Admin dashboard shows update counts and review indicators.
3. Admin can create and edit an update with department, category, type, summary, explainer fields, eligibility, benefits, deadline, urgency and official source.
4. Admin can mark an item verified only after checking the original source.
5. Admin can set an optional publication schedule.
6. Scheduled content is not included in the public feed until its scheduled time.
7. Admin can remove outdated or incorrect entries.

## 7. Content model and governance
Each update contains: title, department, category, type, summary, who, what, when, how, eligibility, benefits, deadline, urgency, source name, source URL, verification status, publication date and optional scheduled date.

**Editorial workflow:** locate the original government source → confirm department and publication context → write a neutral plain-language summary → check dates and eligibility → add the source link → second-check important details where possible → mark verified → publish or schedule → review/update when the source changes.

Demo entries included with the project are **illustrative examples**. They are deliberately marked unverified and must not be treated as current government notifications or confirmed deadlines.

## 8. Non-functional requirements
- **Usability:** clear navigation, readable typography and predictable page structure.
- **Performance:** target page load under 3 seconds on suitable hosting and network conditions; this must be measured after deployment.
- **Security:** bcrypt password hashing, JWT-protected routes, admin-role checks and environment-managed secrets.
- **Scalability:** department field and content model can represent central, state and local information.
- **Accessibility:** responsive layouts, semantic controls, visible labels and keyboard-usable navigation.
- **Low data usage:** text-first content and no mandatory large media assets.
- **Reliability:** official source references and human verification workflow.

## 9. High-level user journeys
**Citizen:** Open site → browse/search → choose category → open explainer → review action points and dates → open official source → save/share.

**Admin:** Sign in → review dashboard → create/edit content → enter official source → verify after source check → publish now or schedule → maintain/update content.

## 10. KPIs
- Daily and monthly active users.
- Number of explainers published and reviewed.
- Explainer read-through rate.
- Number of saves and shares.
- Returning-user rate.

These are proposed measurement indicators. Analytics tracking is not enabled in this Phase 1 build.

## 11. Assumptions, risks and constraints
- Citizens want simpler explanations of public information.
- Official departments publish authoritative source material.
- Language diversity requires future localisation.
- Human review is necessary to prevent misinterpretation.
- Dates and scheme conditions can change; users must confirm them at the source.
- The platform does not replace the responsible government department or professional advice.

## 12. Future enhancements
- Android and iOS applications.
- Marathi, Hindi and additional regional languages.
- Opt-in personalised reminders and civic calendar.
- Audio/voice explainers and accessibility improvements.
- AI-assisted first drafts with mandatory human review.
- Official data/feed integrations with MyGov, PIB and state portals.
- Privacy-conscious analytics and content audit history.
