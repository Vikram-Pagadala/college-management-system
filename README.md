# CampusLoom · College Management System

![CampusLoom logo](logo.svg)

CampusLoom brings together academic departments, student rosters, course enrolment, attendance and results, weekly timetables, sample fee ledgers, career pathways, advising appointments and campus notices.

[Open the app](https://vikram-pagadala.github.io/college-management-system/) · [Contribute](CONTRIBUTING.md) · [Share feedback](https://github.com/Vikram-Pagadala/college-management-system/discussions)

## Quick start

1. Run `python3 -m http.server 8000` from the repository, or visit the published Pages site.
2. Open the sample workspace and follow Quick guide.
3. Add a sample student; assign a department and semester. Enrol in a course; record attendance and a grade.
4. Schedule a class or advising appointment; review fee and placement records; publish a sample notice. The overview charts update immediately.
5. Try mobile navigation, the remembered light/dark/system appearance, search, sortable record lists, detail panels, CSV exports and local reset.
6. Communication includes three fixed public-notice templates. Review one and open WhatsApp. You choose a recipient and confirm send in WhatsApp. CampusLoom neither sends messages automatically nor embeds student names, grades, contacts, amounts or credentials.

## Architecture & limits

Static HTML/CSS/JS, dependency-free, browser-local storage of synthetic records only. Sample workspace entry is not production authentication. No real student information, shared accounts, permissions, live payments, campus map, bookings or WhatsApp Business API. The campus guide is an illustrative workflow menu. Do not use confidential or real records. Production use requires secure authentication, a server-side database, consent and messaging integration, privacy/security review and compliance work.

## Development

Node 22+: `npm test` and `node --check app.js`. Serve via a local HTTP server for UI verification. See [CONTRIBUTING.md](CONTRIBUTING.md). MIT licensed.
