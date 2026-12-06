# Prototype features (draft)

This document describes the features explored in an early interactive mockup of rare-connect. The mockup is not part of this repository yet. It used fictitious people only. Everything below is a hypothesis to validate with patient associations, patient partners and health professionals.

## Accounts and roles

- Sign-up with a role (patient, carer, health professional, researcher, volunteer, support committee member, administrator), first name or pseudonym, e-mail and location.
- Adults only, with explicit consent to the processing of data that may reveal health information.
- E-mail confirmation by one-time code, password reset by e-mail, password rules, account deletion with confirmation.
- Roles that grant extra trust (health professional, researcher, support committee, administrator) require manual validation by an administrator.

## Map and search

- Interactive map with zoom by region, department and city, and a list that follows the filters.
- Search by name, speciality or city, and filters by category.
- Location precision limited to the town, never an exact address.
- Patients and carers are hidden by default. Being visible is an explicit choice, and it lets others send connection requests.

## Profiles and privacy

- Optional profile: photo, short description, city, contact details.
- Each piece of information can be shown or hidden separately.
- A preview shows exactly what other members see.
- Health professionals can add appointment links.

## Connections and messaging

- Connection requests with an introduction message, accepted or declined by the other person.
- Private messaging between accepted contacts, with photos and links.
- Discreet notifications: no message content and no health information in e-mails or push notifications.
- Introductions between two members, proposed by a moderator or administrator, and effective only when both accept.

## Community discussion feed

- Opt-in: members choose whether to see and write in the feed.
- Posts have a topic and a territory (region, department or whole country), and can be filtered.
- Members can report a post. Moderators can keep or delete it.
- Moderators are appointed by administrators, and moderator topics are configurable.

## Safety

- A visible "I need to talk" button for low mood (not a medical emergency). It sends a message to volunteers who agreed to answer.
- Emergency numbers are always displayed (112 and 15 in France, and a national suicide prevention line).
- Profile reporting, with administrator review and the possibility to suspend an account.
- Reminder that the service does not handle emergencies and does not replace medical advice.

## Administration

- Dashboard with counts of members, pending validations and reports.
- Validation queue for accounts and requests.
- Member management: change category, appoint a moderator, suspend or reactivate.
- Content management: news and events, discussion topics, testimonials to review before publication.
- Settings: open or close registrations, manual validation, displayed emergency numbers.
- Audit log of administrative actions.

## Not decided yet

- Hosting suited to health data, retention periods, impact assessment (DPIA) and data protection officer.
- Identity and professional verification method for health professionals.
- How consent for real-world data collection is presented and withdrawn.
- Technical stack and native app versus web app.
