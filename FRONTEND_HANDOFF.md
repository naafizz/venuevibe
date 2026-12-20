# VenueVibe Frontend Handoff
## Structure
index.html (landing) | css/style.css | data/demo-data.js (DATA: cats, rooms, bookings, users, notes, logs) | js/components.js (toast, modal, badge, sidebar shell, NAV) | js/app.js (page renderers) | pages/login.html, register.html | pages/{student,dean,admin}/*.html
Every page is a thin shell: `<body data-role data-page data-base>` + 3 scripts. Add a page = add a renderer in js/app.js `P` and an entry in NAV.
## Pages
Public: index, login, register. Student: dashboard, rooms, room?id=, booking, bookings, calendar, notifications. Dean: dashboard, rooms, room?id=, calendar, priority, history, notifications. Admin: dashboard, manage-rooms, manage-categories, manage-users, manage-bookings, calendar, notifications, history, audit-logs.
## Form field names
login: email, password, role (demo). register: full_name, email, password, confirm_password. booking/priority: room_id, booking_date, start_time, end_time, purpose. room modal: name, category_id, capacity, equipment, status. category: category_name. reject/bump modal: reason.
## Key IDs
#sidebar #menu #roleSwitch #content #modal #toasts #bf (booking form) #pf (priority form) #cw (conflict warning) #bump #rg (room grid) #cf #lq #hq #hs #uq #cr (calendar room filter)
## Statuses / CSS
Pending, Approved, Rejected, Cancelled, Bumped -> classes `.badge.st-<status>` and `.ev.st-<status>`. No external JS/CSS deps.
## Demo data shape
room{id,name,cat,cap,eq[],ok,ic} booking{id,room,user,date,s,e,purpose,st} user{id,name,email,role,on} note{id,t,m,un} log{id,time,who,act}. All edits are in-memory only and reset on reload.
## Part 2 (Core PHP + MySQL) requirements
- Replace demo role switch (#roleSwitch) and login redirect with real sessions; enforce role access server-side per folder.
- Hash passwords (password_hash), CSRF tokens in every form, prepared statements, output escaping (esc()), server-side validation duplicating client rules.
- Overlap check in a transaction: same room/date, start < other end AND other start < end, status in Pending/Approved.
- Priority bump: transaction marks conflicting bookings Bumped, inserts Dean booking Approved, writes notification with reason + audit log.
- Replace DATA with endpoints returning JSON of the shapes above; keep field names. Move shared header/footer into PHP includes; store room images in Cloudinary/S3 (demo uses emoji gradients, no image files).
- Reminders: scheduled job creating notifications before booking start.
