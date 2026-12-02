# Office Hour Scheduler with Waitlist

ECE1779 Introduction to Cloud Computing, University of Toronto, Fall 2026. Group 18.

**Live application:** https://officehourscheduler.me (API documentation: https://officehourscheduler.me/docs)

> **Credentials sent to TA.** 

---

## Team Information

| Name | Student number | Email |
|---|---|---|
| Andrew Tong | 1004914033 | andrews.tong@mail.utoronto.ca |
| Marcel Guim Marzo | 1013520860 | marcel.guim@mail.utoronto.ca |


## Motivation

Currently, office hours for professors are specified with fixed timeframes. These are workable but pose two logistical issues: the number of students may exceed the available time, and the office hour time itself may not align with student availabilities. These issues interfere with students who require further assistance in understanding course material and are difficult for professors to accommodate due to scheduling concerns and unpredictable volume. A third problem makes both worse: when a student who has arranged a time cancels late or does not show, nobody else learns that the time is free, so it goes unused while other students are still looking for one.

Students are the primary users of the application, as they need to find and secure help at a time that works for them and to be told quickly when a time they wanted opens up. Professors are the second group; their scheduled time is limited, and they want it used by students who need it without managing bookings and cancellations by hand.

This problem is worth addressing because access to timely academic support can significantly influence a student's understanding of material. When office hours are overcrowded or inaccessible, students may be left without clarification on important concepts, which can negatively affect their learning experience. Professors are also placed under pressure when they must assist unpredictable numbers of students within a limited timeframe.

## Objectives

The project had two kinds of goals. The first is an application that solves the problem in the Motivation. The second is a cloud deployment that meets the course requirements and stays correct when it runs on several machines.

### Application objectives

1. **Book a time that fits.** Students enroll in their courses, see every upcoming office-hour slot of those courses in Toronto time, and book one. Each slot holds one student, so a booking is a guaranteed time with the professor rather than a place in a crowded room.
2. **Reuse freed time.** A student who finds a slot taken joins a waitlist that can cover several slots of the same course on the same day ("any of these works for me"). When a booked slot is released, the next three waitlisted students, in the order they joined, receive an email with a yes/no link and five minutes to answer. The highest-ranked "yes" gets the slot. If nobody accepts, the next three are asked. Time that would otherwise go unused goes to a student who wants it.
3. **Stay correct under concurrency.** Two students clicking the last slot at the same moment must produce exactly one booking. This is enforced by the database, not by application code. An offer's five-minute deadline must survive a pod restart and must not be resolved twice when several backend replicas run at once.
4. **Let professors manage hours, not bookings.** Professors create courses, post slots with a location, see who booked each slot and who is waiting, and cancel a slot. Cancellations and re-offers happen automatically.

### Deployment and implementation objectives

1. **Security:** serve the application on a public domain over HTTPS, hash passwords with bcrypt in the backend, authorise requests with short-lived JWT access tokens and revocable refresh tokens, and keep every credential in Kubernetes Secrets instead of the repository.
2. **Persistent state and recovery:** keep PostgreSQL data on a DigitalOcean Volume so that it survives pod restarts and rescheduling, and take a nightly backup to DigitalOcean Spaces with a documented restore procedure. The accepted Recovery Point Objective is 24 hours.
3. **Orchestration and scaling:** run on DigitalOcean Kubernetes with at least two stateless backend replicas. Kubernetes replaces failed pods automatically, and a Horizontal Pod Autoscaler adds replicas under load.
4. **Email from the cloud:** send offer emails from the DigitalOcean deployment even though DigitalOcean blocks outbound SMTP. The emails therefore go through an external provider (the Gmail API over HTTPS).
5. **Observability:** watch node CPU, memory and disk with DigitalOcean Monitoring and email both team members when CPU stays high.


## Technical Stack

| Layer | Technology |
|---|---|
| Backend | Node.js 24, Express 5, plain JavaScript (ES modules) |
| Database | PostgreSQL 18, raw SQL through the `pg` driver (no ORM) |
| Frontend | Plain HTML and JavaScript, served by the backend (`backend/public/`) |
| Auth | bcrypt password hashes, 15-minute JWT access tokens, refresh token in an httpOnly cookie |
| Email | Gmail API over HTTPS with OAuth 2.0 (DigitalOcean blocks outbound SMTP) |
| Containers | Docker. Docker Compose for local development only |
| Orchestration | Kubernetes: DigitalOcean Kubernetes (DOKS) in production, minikube to test manifests |
| Cloud provider | DigitalOcean: DOKS (3 nodes, `s-1vcpu-2gb`, region `tor1`), Load Balancer, Block Storage Volume, Spaces, Container Registry, DNS, Let's Encrypt certificate, Monitoring alerts |
| Autoscaling | Horizontal Pod Autoscaler on CPU and memory (metrics-server) |
| Backups | Nightly `pg_dump` CronJob to a private DigitalOcean Spaces bucket |

### Why these choices

**Kubernetes over Docker Swarm.** Swarm is simpler and reuses the Compose file format, but it has no built-in autoscaler. Kubernetes gave us the Horizontal Pod Autoscaler, readiness probes, Jobs and CronJobs for migrations and backups, and StatefulSets with persistent volume claims, at the cost of a steeper learning curve.

**Compose for development, Kubernetes for production.** Both run the same image. Compose manages containers on one machine: it orders startup with `depends_on` and health checks, but cannot move a container to another machine or scale replicas. Kubernetes has no startup ordering between workloads, so the deployment steps wait for `postgres-0` before running the migration Job, and a backend pod receives traffic only after its readiness probe (`/health`, which queries the database) succeeds.

**PostgreSQL in a StatefulSet, not a managed database.** A managed database would have hidden the persistent-storage work. The Volume is `ReadWriteOnce` (one node at a time), so there is one PostgreSQL instance: a single point of failure, unavailable while Kubernetes reschedules it.

**No cache or read replica.** Either could serve stale availability and cause duplicate offers. Every query goes to the primary, and correctness comes from database constraints and transactions. Scaling therefore stops at the database: the HPA adds backend pods, not database capacity.

**Raw SQL, no ORM.** The concurrency rules (a conditional `UPDATE`, partial unique indexes, `FOR UPDATE SKIP LOCKED`) can be read directly in the model files.

**TLS at the load balancer.** DigitalOcean issues and renews the certificate. Traffic from the load balancer to the pods is unencrypted HTTP, the usual tradeoff of terminating TLS there.

### Architecture

![Architecture](architecture-full.png)

Request path: browser → DigitalOcean Load Balancer (TLS terminated here) → Kubernetes `LoadBalancer` Service → one of 2 to 10 backend pods → `postgres` headless Service → the single PostgreSQL pod (StatefulSet), whose data lives on a 1 GiB DigitalOcean Volume (PersistentVolumeClaim, storage class `do-block-storage-retain`).

Every backend pod also runs two background loops: the **offer worker**, which resolves expired offer rounds, and the **email outbox loop**, which sends queued emails. The full design is in [`docs/design.md`](docs/design.md) and the schema in [`docs/schema.md`](docs/schema.md).

## Features

### Application features

**Accounts and roles.** Students register on the login page. Professor accounts are seeded by the team (`backend/scripts/seed-professors.js`), so nobody can register as a professor. The role (`PROFESSOR` or `STUDENT`) is a claim in the JWT. Routes are checked by role, and professor routes that take an ID also check that the professor owns the course.

**Courses and enrollment.** Professors create courses (code and name). Students search for courses, enroll, and can drop a course. Dropping a course releases the student's bookings in it, removes their waitlist entries for it, cancels their pending offers, and offers each freed slot to the waitlist.

**Office hours.** A professor posts a slot with a date, start and end time, and location. There is no edit: to change a slot, the professor cancels it and posts a new one. Cancelling emails the booked student. A cancelled slot is not offered to the waitlist.

**Booking rules,** enforced in PostgreSQL:
- One student per slot. Two simultaneous requests for the last slot produce exactly one booking: the booking is a conditional `UPDATE` on the slot inside a transaction, and only one request can succeed.
- One booking per student per course per day (a partial unique index).
- A slot that has started or been cancelled cannot be booked, and a booking cannot be cancelled after its slot has started.
- A slot that is currently being offered to the waitlist cannot be booked directly (409), so the waitlist keeps its priority.

**Waitlist.** A student picks one or more taken slots of the same course on the same day and joins with them. They have one entry per course per day. Their place is set by the time they joined, so leaving and rejoining puts them at the back. A student who already holds a booking for that course and day cannot join its waitlist.

**Offer rounds.** When a booked slot is released:
1. The first three waitlist entries (by join time) that include the slot each get an offer by email. The link expires after five minutes, or when the slot starts if that is sooner.
2. Each answer is applied immediately. The slot goes to the highest-ranked "yes" once everyone ranked above has answered "no" or run out of time. A "yes" from rank 1 wins at once.
3. If everybody says no, or the round expires without a "yes", the next three are asked. No round opens after the slot has started.
4. Awarding is one transaction: the slot is re-checked and booked, the winner's waitlist entry for that day is removed, and any of their other pending offers that would break the one-booking-per-day rule are cancelled.

Offer deadlines are stored in PostgreSQL, not in memory. Every backend pod runs an offer worker that resolves expired rounds, and `SELECT ... FOR UPDATE SKIP LOCKED` ensures that only one pod resolves a given round. A round therefore survives a pod restart and works with any number of replicas.

**Offer links.** The link carries a single-use token. The database stores only a hash of the token. The token sits after the `#` in the URL, so it is never sent in a page request. Opening the link only displays the offer; the answer is sent only when the student presses a button. Email scanners that open links therefore cannot answer for the student.

**Reliable email.** Emails are written to an `email_outbox` table in the same transaction as the change that causes them (an offer, an award, a cancellation). A loop in every backend pod sends them and retries failures. If Gmail is unreachable, emails are delayed, not lost. There are three emails: offer, award and cancellation.

**API documentation.** The 24 endpoints are documented with Swagger UI at [`/docs`](https://officehourscheduler.me/docs). This is the 22 endpoints of the proposal plus `POST /auth/refresh` and `POST /auth/logout`, which the refresh-token design required.

### How the course requirements are met

| Requirement | Implementation |
|---|---|
| Containerization | `backend/Dockerfile` builds one image that serves the API and frontend and also runs the migration and seed Jobs. `docker-compose.yml` runs PostgreSQL, the migrations and the backend for local development only. |
| State management | PostgreSQL 18 runs as a StatefulSet with a 1 GiB PersistentVolumeClaim on a DigitalOcean Volume (storage class `do-block-storage-retain`, so the Volume is kept even if the claim is deleted). Schema changes run as a Kubernetes migration Job that records applied files in `schema_migrations`. |
| Deployment provider | DigitalOcean: DOKS cluster (3 × `s-1vcpu-2gb`, `tor1`), Load Balancer, Container Registry, Spaces, DNS and a Let's Encrypt certificate. |
| Orchestration | Kubernetes: backend Deployment (2 or more replicas, readiness probe on `/health`), `LoadBalancer` and headless Services, PostgreSQL StatefulSet, migration and seed Jobs, backup CronJob, HPA, ConfigMap and Secrets. The same manifests are tested on minikube. |
| Monitoring and observability | DigitalOcean Monitoring graphs node CPU, memory and disk. An alert policy emails both members when node CPU stays above 70% for 5 minutes. `kubectl get hpa`, `kubectl top pods` and `kubectl logs` show the pods. Limitation: DigitalOcean sees machines, not application behaviour. |
| Advanced feature: auto-scaling | HPA from 2 to 10 backend replicas, targeting 70% average CPU (of the 200m request) or 256 MiB average memory. It scales down after 60 seconds below target. The database is a single instance, so scaling stops there. |
| Advanced feature: security | HTTPS on `officehourscheduler.me` with TLS terminated at the load balancer and HTTP redirected to HTTPS. bcrypt password hashes. 15-minute access tokens kept in memory, plus 7-day refresh tokens in an httpOnly, `Secure` cookie, stored hashed and revoked on logout. Role and ownership checks. Kubernetes Secrets. Hashed single-use offer tokens. |
| Advanced feature: backup and recovery | A CronJob runs `pg_dump` at 03:00 Toronto time every night and uploads the dump to a private Spaces bucket. The restore procedure, including restoring into a fresh PostgreSQL pod, is in [`docs/backup-restore.md`](docs/backup-restore.md). RPO 24 hours. |
| Advanced feature: external service integration | Offer, award and cancellation emails are sent through the Gmail API over HTTPS with OAuth 2.0, because DigitalOcean blocks outbound SMTP. |

## User Guide

Open https://officehourscheduler.me. All times are shown in Toronto time. Every action shows a short confirmation or error message at the top of the page.

### Logging in and registering

- **Students:** under "New student? Create an account", enter a name, an email and a password of at least 8 characters, then log in on the left.
- **Professors:** professor accounts are created by the team. Log in with the credentials provided in the email to the TA.

After login you land on the student or professor page for your role. You stay logged in across page reloads until you press **Log out** or stop using the app for 7 days.

### Professor

1. **Create a course.** Under "My courses", enter a code (for example `ECE1779`) and a name, then press **Create**. The table shows how many students are enrolled.
2. **Post an office hour.** Under "New office hour", choose the course, date, start and end time, and location, then press **Add**. Each office hour holds one student. To post several, add them one by one.
3. **Follow your office hours.** "My office hours" lists your upcoming slots. Filter by course, or tick "show past and cancelled". Each slot shows one of these states:
   - **Free:** nobody has booked it.
   - **Booked:** a student holds it.
   - **Offered to the waitlist:** an offer round is running and the slot is waiting for answers.
   - **Cancelled.**

   If students are waiting for a slot, press the **N waiting** button to see their names in waitlist order.
4. **Cancel an office hour.** Press **Cancel** on an upcoming slot. The booked student, if any, is emailed. The slot is not offered to the waitlist. To move an office hour, cancel it and post a new one.

### Student

1. **Enroll in a course.** Under "My courses" → "Find a course", search by code or name and press **Enroll**. To drop a course, press **Drop** next to it in "My courses". Your bookings and waitlist entries for that course are then released.
2. **Book an office hour.** "Office hours of my courses" lists upcoming slots, grouped by course and day. Press **Book** on a **Free** slot. You can hold one booking per course per day, so the other Book buttons of that day are disabled once you have one.
3. **Join a waitlist.** If the slots you want are **Taken**, tick "waitlist" next to each one you would accept (same course and day), then press **Join waitlist with ticked slots**. Your place depends on when you joined. "My waitlist" shows your entries. Leaving and joining again puts you at the back.
4. **Answer an offer.** When one of your waitlisted slots frees up and you are among the next three in line, you receive an email titled "Office hour available: \<course\>". Open the link before the deadline in the email (five minutes) and press **Yes, I want it** or **No, thanks**. The page then tells you the result:
   - **Booked:** the slot is yours and appears under "My bookings". You also get a confirmation email.
   - **Waiting:** you said yes, but a higher-ranked student has not answered yet. You get an email if the slot becomes yours.
   - **Declined:** you said no. You stay on the waitlist for your other slots.

   While an offer is open, "My waitlist" shows "Offer waiting: check your email".
5. **Cancel a booking.** Under "My bookings" (or in the slot list), press **Cancel** before the slot starts. If students are waiting, the slot is offered to them.

### API

The REST API can be used directly through Swagger UI at https://officehourscheduler.me/docs. Call `POST /auth/login`, copy the `token` from the response, and paste it into **Authorize**.

## Development Guide

### Repository layout

```
backend/
  Dockerfile            one image for the API, migration Job and the seed Job
  migrations/           numbered SQL migrations (001_init.sql)
  scripts/migrate.js    migration runner
  scripts/seed-professors.js   creates professor accounts from SEED_PROFESSORS
  src/                  Express app: src/modules/<name>/ routes → controller → services → model (SQL)
  src/email/            Gmail sender and email outbox
  public/               frontend (HTML, CSS, JS)
  test/                 integration tests against a real PostgreSQL
k8s/base/               DigitalOcean manifests
k8s/base/minikube/      minikube variants (local image, no TLS, no email)
docs/                   design, schema, backup and restore
docker-compose.yml      local development stack
.env.example            template for the local .env
```

### Prerequisites

- Docker Desktop (or Docker Engine with the Compose plugin)
- Node.js 22 or later, only to run the tests
- For the cluster: `kubectl`, `doctl` (DigitalOcean CLI), and for local Kubernetes `minikube`

### 1. Configure the environment

```sh
git clone <this repository> && cd <repository folder>
cp .env.example .env
```

Edit `.env` (it is git-ignored). Alternatively, replace its contents with section 3 of `secrets.txt`.

| Variable | Required | Meaning |
|---|---|---|
| `DB_NAME`, `DB_USER`, `DB_PASSWORD` | yes | Local PostgreSQL database and credentials. Compose creates them on first start |
| `DB_PORT` | no | Port published on `127.0.0.1` (default 5432). Change it if 5432 is in use |
| `JWT_SECRET` | yes | At least 32 characters. The backend refuses to start otherwise. `openssl rand -base64 48` |
| `PUBLIC_BASE_URL` | no | Base of the links in offer emails (default `http://localhost:8080`) |
| `OFFER_WINDOW_SECONDS` | no | Offer window (default 300). Lower it to test rounds quickly |
| `GMAIL_CLIENT_ID`, `GMAIL_CLIENT_SECRET`, `GMAIL_REFRESH_TOKEN` | no | Gmail API credentials. Empty: emails are printed to the log |
| `EMAIL_FROM` | no | Sender. Must be the authorised Gmail account. Empty: that account's address |
| `SEED_PROFESSORS` | for seeding | JSON array on one line: `'[{"name":"...","email":"...","password":"..."}]'` |

Optional tuning variables with defaults are documented in `backend/src/config.js` (`OFFER_BATCH_SIZE=3`, `ACCESS_TOKEN_TTL_SECONDS=900`, `REFRESH_TOKEN_TTL_DAYS=7`, `COOKIE_SECURE=false`, `BCRYPT_COST=10`).

### 2. Run the stack with Docker Compose

```sh
docker compose up --build
```

Compose starts three services in order:
1. `postgres`: PostgreSQL 18, data in the named volume `pgdata`.
2. `migrate`: applies `backend/migrations/*.sql`, then exits.
3. `backend`: the API and frontend on http://localhost:8080.

Check it:

```sh
curl http://localhost:8080/health        # {"status":"ok"}
```

Open http://localhost:8080 for the app and http://localhost:8080/docs for Swagger UI. The Authorize button takes the `token` from `POST /auth/login`.

### 3. Create professor accounts

Professors cannot register through the API. Students can register on the login page. With the stack running, from the repository root:

```sh
set -a; source .env; set +a
docker compose run --rm -e SEED_PROFESSORS migrate node scripts/seed-professors.js
```

Running it again updates the names and passwords. It refuses an email that already belongs to a student.

### 4. Read emails locally

Compose sets `DEV_MAILBOX=true`. Every email the app sends, including offer links, is listed at http://localhost:8080/mailbox.html. If the `GMAIL_*` variables are set, the emails are also delivered for real. Never set `DEV_MAILBOX` in the cluster: the mailbox has no authentication.

### 5. Database and storage

- Schema: `backend/migrations/001_init.sql`, described in `docs/schema.md`. New schema changes go in a new numbered file. The runner applies each file once, in a transaction.
- Inspect the local database: `docker compose exec postgres psql -U "$DB_USER" -d "$DB_NAME"` (after `set -a; source .env; set +a`).
- Reset everything: `docker compose down -v` deletes the `pgdata` volume.

### 6. Run the tests

The tests run against a separate database, `<DB_NAME>_test`, on the Compose PostgreSQL. They create and migrate it automatically.

```sh
docker compose up -d postgres
cd backend
npm ci
npm test
```

They cover auth, courses, office hours, waitlist, offer rounds and email, including two concurrent requests for the last slot (exactly one booking) and offer-round resolution by the worker.

### 7. Gmail API credentials (only to send real email with your own account)

DigitalOcean blocks outbound SMTP, so the backend calls the Gmail API over HTTPS with an OAuth refresh token:

1. In Google Cloud Console, create a project and enable the **Gmail API**.
2. Configure the OAuth consent screen and add the sending Gmail account as a test user. While the app is in *Testing*, Google expires refresh tokens after 7 days. Publish it to *In production* for a long-lived token.
3. Create an OAuth client ID of type *Web application* with the redirect URI `https://developers.google.com/oauthplayground`.
4. In the OAuth 2.0 Playground, under settings, choose "Use your own OAuth credentials". Authorise the scope `https://www.googleapis.com/auth/gmail.send` while signed in as the sending account, then exchange the code for tokens.
5. Put the client ID, client secret and refresh token in `GMAIL_CLIENT_ID`, `GMAIL_CLIENT_SECRET` and `GMAIL_REFRESH_TOKEN`.

---

## Deployment Information

**Live URL:** https://officehourscheduler.me

### Test the manifests on minikube

```sh
minikube start --cpus=2 --memory=4096
minikube addons enable metrics-server
eval "$(minikube docker-env)"
docker build -t office-hour-scheduler:1.0 backend

set -a; source .env; set +a
kubectl create secret generic postgres-secret \
  --from-literal=POSTGRES_DB="$DB_NAME" --from-literal=POSTGRES_USER="$DB_USER" \
  --from-literal=POSTGRES_PASSWORD="$DB_PASSWORD"
kubectl create secret generic api-secret \
  --from-literal=JWT_SECRET="$JWT_SECRET" --from-literal=SEED_PROFESSORS="$SEED_PROFESSORS" \
  --from-literal=API_KEY=unused

# minikube has no DigitalOcean storage class: use its default one
sed 's/do-block-storage-retain/standard/' k8s/base/postgres-pvc.yaml | kubectl apply -f -
kubectl apply -f k8s/base/postgres-service.yaml -f k8s/base/postgres-statefulset.yaml
kubectl wait --for=condition=ready pod/postgres-0 --timeout=180s

kubectl apply -f k8s/base/minikube/migration-job.yaml
kubectl wait --for=condition=complete job/database-migration --timeout=120s
kubectl apply -f k8s/base/minikube/seedprof-job.yaml
kubectl apply -f k8s/base/minikube/backend-configmap.yaml -f k8s/base/minikube/backend-deployment.yaml
kubectl port-forward deployment/office-hour-scheduler 3000:3000   # http://localhost:3000
```

### Deploy to DigitalOcean from scratch

Everything below uses your own DigitalOcean account. Run all commands from the repository root. The values for the Secrets are in `secrets.txt` (section 2), or you can choose your own.

**1. Account and CLI**

```sh
doctl auth init                       # paste a DigitalOcean API token
```

**2. Container registry and image**

```sh
doctl registry create <registry-name> --region tor1
doctl registry login
docker buildx build --platform linux/amd64 -t registry.digitalocean.com/<registry-name>/office-hour-scheduler:1.1 --push backend
```

The DOKS nodes are amd64, so build for that platform on Apple Silicon. The manifests reference `registry.digitalocean.com/ece1779/office-hour-scheduler`. Point all three at your image and use the same tag everywhere (`backend-deployment.yaml` currently says `1.1`, the Jobs say `1.0`):

```sh
sed -i '' 's#registry.digitalocean.com/ece1779/office-hour-scheduler:[0-9.]*#registry.digitalocean.com/<registry-name>/office-hour-scheduler:1.1#' \
  k8s/base/backend-deployment.yaml k8s/base/migration-job.yaml k8s/base/seedprof-job.yaml   # macOS sed; on Linux drop the ''
```

**3. Kubernetes cluster**

```sh
doctl kubernetes cluster create office-hour-scheduler --region tor1 \
  --node-pool "name=pool;size=s-1vcpu-2gb;count=3"
doctl kubernetes cluster kubeconfig save office-hour-scheduler
doctl kubernetes cluster registry add office-hour-scheduler   # creates the image pull secret
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.9.1/components.yaml
kubectl get storageclass          # do-block-storage-retain must be listed
```

`registry add` puts the pull secret on the `default` service account, so the manifests need no `imagePullSecrets`. The metrics server is needed by the HPA and by `kubectl top`.

**4. Secrets**

Use the three `kubectl create secret` commands in section 2 of `secrets.txt`, or the same commands with your own values:

| Secret | Keys | Used by |
|---|---|---|
| `postgres-secret` | `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | PostgreSQL, backend, migration, seed, backup, restore |
| `api-secret` | `JWT_SECRET`, `GMAIL_CLIENT_ID`, `GMAIL_CLIENT_SECRET`, `GMAIL_REFRESH_TOKEN`, `SEED_PROFESSORS`, `API_KEY` | backend, seed Job. `API_KEY` is referenced by the Deployment but not read by the app; any value works |
| `spaces-backup-secret` | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `SPACES_BUCKET`, `SPACES_ENDPOINT` | backup CronJob, restore Job |

The Deployment requires all three Gmail keys. To run without email, create them with empty values: `--from-literal=GMAIL_REFRESH_TOKEN=` and so on. Emails then go to the pod log.

**5. Database**

```sh
kubectl apply -f k8s/base/postgres-pvc.yaml -f k8s/base/postgres-service.yaml -f k8s/base/postgres-statefulset.yaml
kubectl wait --for=condition=ready pod/postgres-0 --timeout=300s
kubectl apply -f k8s/base/migration-job.yaml
kubectl wait --for=condition=complete job/database-migration --timeout=180s
kubectl apply -f k8s/base/seedprof-job.yaml
kubectl logs job/seed-professor                 # "created professor ..."
```

A Job's pod template cannot be changed in place. To run a Job again (a new migration, new professors), delete it first: `kubectl delete job database-migration`.

**6. Domain and HTTPS** (skip for plain HTTP)

The domain's nameservers must point to `ns1/ns2/ns3.digitalocean.com`.

```sh
doctl compute domain create <your-domain>
doctl compute certificate create --type lets_encrypt --name ohs-cert \
  --dns-names <your-domain>,*.<your-domain>
```

Set `PUBLIC_BASE_URL` in `k8s/base/backend-configmap.yaml` to `https://<your-domain>`.

**Without a domain:** in `k8s/base/backend-service.yaml`, delete the three annotations `do-loadbalancer-tls-ports`, `do-loadbalancer-certificate-name` and `do-loadbalancer-redirect-http-to-https`, and delete the `https` port. In the ConfigMap, set `COOKIE_SECURE: "false"` and `PUBLIC_BASE_URL: "http://<load balancer IP>"`. With `COOKIE_SECURE: "true"` over plain HTTP, the browser drops the refresh cookie and sessions end after 15 minutes.

**7. Backend, load balancer and autoscaling**

```sh
kubectl apply -f k8s/base/backend-configmap.yaml -f k8s/base/backend-deployment.yaml \
  -f k8s/base/backend-service.yaml -f k8s/base/backend-hpa.yaml
kubectl get service office-hour-scheduler -w      # wait for EXTERNAL-IP
```

With a domain, point it at the load balancer:

```sh
doctl compute domain records create <your-domain> --record-type A --record-name @ --record-data <EXTERNAL-IP>
curl https://<your-domain>/health                 # {"status":"ok"}
```

Check autoscaling: `kubectl get hpa` and `kubectl top pods`. The HPA keeps 2 to 10 replicas, scaling at 70% CPU or 256 MiB average memory.

**8. Backups**

Create a private Spaces bucket in `tor1` and an access key limited to it. Then create `spaces-backup-secret` and apply the CronJob (03:00 Toronto time every night):

```sh
kubectl apply -f k8s/base/backup-cronjob.yaml
kubectl create job --from=cronjob/postgres-backup backup-manual-$(date +%s)   # run one now
```

The restore procedure, including restoring into a fresh PostgreSQL pod, is in [`docs/backup-restore.md`](docs/backup-restore.md). `k8s/base/restore-job.yaml` is destructive and is never applied with the rest.

**9. Monitoring**

DigitalOcean Monitoring collects CPU, memory and disk for the nodes. The alert policy emails both members when node CPU stays above 70% for 5 minutes:

```sh
doctl monitoring alert create --type v1/insights/droplet/cpu --compare GreaterThan --value 70 \
  --window 5m --tags k8s:<cluster-id> --emails <email1>,<email2> \
  --description "CPU Utilization Percent is running high"
```

`doctl kubernetes cluster list` shows the cluster ID. Application logs: `kubectl logs deploy/office-hour-scheduler`.

**10. Update the application**

```sh
docker buildx build --platform linux/amd64 -t registry.digitalocean.com/<registry-name>/office-hour-scheduler:<new tag> --push backend
kubectl set image deployment/office-hour-scheduler office-hour-scheduler=registry.digitalocean.com/<registry-name>/office-hour-scheduler:<new tag>
kubectl rollout status deployment/office-hour-scheduler
```

If the release adds a migration, run the migration Job with the new tag before the rollout.

**Cost and shutdown:** the cluster, load balancer and Volume are billed hourly. Delete them with `doctl kubernetes cluster delete office-hour-scheduler`, then delete the load balancer and the Volume in the console. The storage class keeps the Volume on purpose.

---

## AI Assistance & Verification (Summary)

AI was used to provide insight and guidance on some decisions/implementations throughout the project, like the optimal choice of orchestration between Kubernetes and Docker Swarm. AI reported that Kubernetes' horizontal pod autoscaling would aid the team in implementing autoscaling as an advanced feature, and thus the team discussed if the feature's potential benefit was even useful and if it would outweigh the additional learning curve over Docker Swarm. By accessing Kubernetes' documentation, the team verified that HPA influences the deployment scaling based on CPU utilization per pod and opted to use it for the project.

In most AI interactions the response was good and error free, but in some cases, like the TLS implementation, the AI model had some outdated information and gave the wrong steps. Because we validated the outputs with the actual documentation we were able to find the correct way of doing it, and eventhough AI didn't give us the all the correct steps it still saved us some time in doing all the initial research ourselves.

## Individual Contributions

**Marcel Guim Marzo**

- Backend:
  - Office hour functionality (creation, book/unbook)
  - Authorization with JWT
  - Email notifications via HTTPS and the Gmail API
- Docker Compose setup for local development
- Domain registration, DNS configuration and TLS encryption
- CronJob nightly backups
- Video demonstrations of project features

**Andrew Tong**

- Backend:
  - Waitlist functionality (waitlist and offers)
  - Initial email notification implementation
- Application frontend
- DOKS orchestration and deployment
- Horizontal pod autoscaling
- DigitalOcean monitoring alert

## Lessons Learned and Concluding Remarks

Throughout the project, the team learned about the versatility and complexity of transitioning a locally run app into cloud architecture. The architecture itself, the specifications for the backend, service and deployment, network distribution, and managing load and resources are all factors that required additional consideration when finishing the project. By separating the backend and database into independently managed Kubernetes resources, we also gained practical experience with Deployments, Services, StatefulSets and PersistentVolumeClaims. In particular, configuring persistent storage for PostgreSQL demonstrated the importance of maintaining data independently of individual container and pod lifecycles.

We also learned how cloud platforms like DigitalOcean simplify some integrations for the end user, like using a registered domain and then automatically creating and renewing a certificate to provide TLS encryption. Using the tools DigitalOcean provides made this process far simpler than doing it all by hand.

## Video Demo

For the final demonstration we have prepared one video with a voiceover, showing the deployment and how the application works, and the three videos presented during the class presentation.

1.https://youtu.be/acPL0Sx_oDI

2. A walkthrough of how to use the application, showing how to book office hours and use the waitlist.
   https://www.youtube.com/watch?v=9PV6L3hzrvQ
3. Data persistence through a pod restart: we delete the pod holding the database, Kubernetes automatically brings it back up, and no data is lost.
   https://www.youtube.com/watch?v=V5ULjVBaoxA
4. Horizontal Pod Autoscaling: we artificially increase the demand on the application and watch Kubernetes add more pods to handle the traffic.
   https://www.youtube.com/watch?v=2Xf5fCkYcvU
