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

## Staff & payroll

Open the sample workspace and choose **Staff & payroll** near the top of the workspace.

1. **Employees:** add or edit sample staff labels, roles, and hourly rates (integer paise).
2. **Leave:** request inclusive dates, then approve or decline. Resolve conflicting shifts before approval.
3. **Shifts:** select an employee, date and same-day start/end; overlapping shifts and approved leave are rejected.
4. **Payroll:** choose a date range and calculate illustrative gross pay from scheduled minutes and the current sample hourly rate, rounded per employee. This is not attendance verification, statutory payroll, a payslip, a shared HR database, or an actual payment.

The workforce area is browser-local and separate from other record models, including existing staff or payroll records. Use fictional labels and amounts; do not enter real employee information. Reset only workforce sample records from the staff workspace. For a dedicated payroll workflow, explore [PayLedger](https://vikram-pagadala.github.io/payroll-management-system/). Send feature ideas through this project's GitHub Discussions.


## Shared sample account

Open the homepage and sign in with `admin@campusloom.com` / `Admin#9999`, or select **Fill account details**. This only opens the browser-local sample workspace; it is not secure authentication. Never use real credentials.


## Interaction and accessibility

Short press feedback, disclosure transitions and success/error feedback use one motion language in light and dark mode. Successful record changes use a small check reveal; informational and failed actions remain distinct. Reduced-motion preferences disable these effects. Native scrolling and keyboard workflows are preserved. No new library or backend is required.

### Reports & exports
Open **Reports & exports** (or the existing Reports section), select the relevant register and filter by its stored date or month where available. Download CSV or choose **Print / Save as PDF** to open the native browser print dialog. Report totals use the matching local sample records; INR amounts preserve their original units. Export files do not include login details. Avoid using real personal information in this sample workspace.
