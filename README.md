# Platform One : Railway Management System

A web-based railway ticketing system. Passengers search trains, pick seats, pay and hold a ticket. Admins manage stations, trains, schedules and fares. Built for **CSE 347: System Analysis and Design** at East West University.

https://github.com/user-attachments/assets/dd82ea46-c9c0-4920-bed2-3ebcdb7f2f1a

---

## Features

**Passenger**
- Register, log in, manage the account
- Search trains by origin, destination and date (tomorrow up to 10 days ahead)
- See live seat availability and choose seats on a coach map
- Pay by bKash or Nagad (simulated; the exact fare is required)
- Get a ticket, view all bookings, cancel before travel (seats go back on sale)
- Browse the public train and station lists
- Works on phone screens

**Admin**
- Separate admin login
- Manage stations, trains and coaches (seats are created automatically)
- Define route stops and schedules with stop times
- Set fares per segment
- View users and a network overview

---

## How it works

**Seats are tracked per segment.** A route is a chain of segments (e.g. Dhaka → Gafargaon → Mymensingh). A booking holds only the segments the passenger rides, so the same seat can be sold again after that passenger gets off.

**Fares are summed per segment.** Fare = sum of the segment fares between the two chosen stops × number of seats. A schedule with unpriced segments cannot be booked.

**Double booking is prevented in two layers.**
1. The booking runs in a transaction and locks the schedule and seat rows with `SELECT ... FOR UPDATE`, then checks for taken segments.
2. A `UNIQUE` key on seat, journey date and segment is the last line of defence at the database level.

In the concurrency test, 12 simultaneous bookings for one seat produce exactly 1 success.

**Security basics.** Passwords are hashed, every form carries a CSRF token, and passenger and admin accounts are separate tables with separate logins.

---

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python 3.10+, Flask 3 |
| Database | MySQL 8 / MariaDB 10.5+ via `mysql-connector-python` (connection pool) |
| Frontend | Jinja templates, plain CSS |
| Tests | End-to-end smoke test (`tests/smoke_test.py`) |

Code is layered as **routes → services → db**.

---

## Getting started

### Prerequisites
- Python 3.10 or newer
- MySQL 8 or MariaDB 10.5+ running locally

### Setup

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Create your environment file
cp .env.example .env          # on Windows: copy .env.example .env
# then edit .env: set DB_USER, DB_PASSWORD and a long random SECRET_KEY

# 3. Create the database, load the schema and apply segment fares
python manage.py init-db      # add --yes to skip the wipe confirmation

# 4. Run the app
python run.py
```

`init-db` creates `railway_db`, loads `database/setup_db.sql`, then applies `database/seed_fares.sql`. It asks before wiping an existing `railway_db`.

### Accounts
- **Admin** (from the demo data): `admin@railway.com` / `system123` and `admin@gmail.com` / `admin123`. These are demo credentials only. Change them with `python manage.py set-password EMAIL`.
- **Passenger:** register on the site, or run `python manage.py create-user`.

### Admin commands

| Command | What it does |
|---|---|
| `python manage.py init-db` | Create and seed the database |
| `python manage.py create-user` | Create a user from the terminal |
| `python manage.py set-password EMAIL` | Reset a user's password |

---

## Testing

```bash
python manage.py init-db --yes
python tests/smoke_test.py
```

The smoke test runs the passenger and admin flows end to end, including the concurrent-booking check. It needs a freshly initialised database. All 63 checks pass on **MariaDB 10.11**.

---

## Project structure

```
Platform-One/
├── platform_one/
│   ├── routes/          # auth, passenger and admin endpoints
│   ├── services/        # booking, seats, catalog and user logic
│   ├── templates/       # Jinja HTML (auth, passenger, admin)
│   ├── static/          # css and logos
│   ├── config.py  db.py  security.py  errors.py
├── database/
│   ├── setup_db.sql     # team schema and demo data
│   └── seed_fares.sql   # segment fares
├── tests/smoke_test.py
├── demo/                # screenshots and walkthrough video
├── manage.py            # admin commands
├── run.py               # app entry point
├── requirements.txt
└── .env.example
```

---

## Database

13 tables, including users, admins, stations, trains, coaches, seats, train routes, schedules, segments, segment fares, bookings and seat allocations. The team schema in `database/setup_db.sql` is used as written. Two small notes on it, with the app's handling:

- The fare `UPDATE`s in `setup_db.sql` run before segments exist, so fares stay 0. `database/seed_fares.sql` fixes this and `init-db` applies it.
- `trains.total_seats` must be greater than 0, so the admin form creates the first coach together with the train. The total is recomputed whenever coaches change.

---

## Limitations

- Payment is simulated: no real bKash or Nagad integration, and cancelling does not refund.
- Tested on MariaDB 10.11 only; MySQL 8 is expected to work but was not tested.
- Not yet included: live GPS tracking, train operator and crew roles, delay and emergency notices.

## Roadmap
- Live tracking and delay alerts
- Operator and crew roles for status, fitness and maintenance updates
- Real payment gateways, refunds, and SMS or email tickets

---

## Screenshots

| | | |
|---|---|---|
| ![Login](demo/screenshots/01-login.png) | ![Search](demo/screenshots/04-search-results.png) | ![Seats](demo/screenshots/06-seat-selected.png) |
| ![Payment](demo/screenshots/07-payment.png) | ![Ticket](demo/screenshots/09-ticket.png) | ![Admin](demo/screenshots/19-admin-overview.png) |

More are in [`demo/screenshots/`](demo/screenshots/).

---

## Team

· Course : CSE 347 System Analysis and Design </br>
· Instructor : Fouzia Risdin, Lecturer, Department of Computer Science & Enginnering, East West University

<table width="100%">
  <thead>
    <tr>
      <th colspan="4" align="center">Team Members</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" width = "350px">Samin Jawad</td>
      <td align="center" width = "350px">Shuchita Tarafder</td>
      <td align="center" width = "350px">Syeda Raisa Tasnim</td>
      <td align="center" width = "350px">Rakteem Saha Rudro</td>
    </tr>
  </tbody>
</table>
