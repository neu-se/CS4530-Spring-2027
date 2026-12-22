---
layout: page
title: Storing Data with Supabase
permalink: /tutorials/week2-supabase
parent: Tutorials
nav_order: 5.5
---

This tutorial covers how to keep GameNite's data in a real database with Supabase. By the end, you'll have a Supabase project connected to your GameNite server, you'll be able to look at your app's data in the Supabase dashboard, and you'll know how to share one database with your team and with a deployment.

It builds on the [Keyv tutorial]({{site.baseurl}}/tutorials/week2-keyv): GameNite's repositories are Keyv stores, and Supabase is just another storage adapter underneath them.

## Contents

- [What is Supabase?](#what-is-supabase)
  - [Why use a database at all?](#why-use-a-database-at-all)
  - [How GameNite uses Supabase](#how-gamenite-uses-supabase)
  - [In-memory storage vs. Supabase](#in-memory-storage-vs-supabase)
  - [What's free?](#whats-free)
- [Setting Up Supabase](#setting-up-supabase)
  - [Step 1: Create a project](#step-1-create-a-project)
  - [Step 2: Copy the connection string](#step-2-copy-the-connection-string)
  - [Step 3: Add the connection string to your server](#step-3-add-the-connection-string-to-your-server)
  - [Step 4: Start the server](#step-4-start-the-server)
- [Looking at Your Data](#looking-at-your-data)
  - [Table Editor](#table-editor)
  - [SQL Editor](#sql-editor)
- [Working as a Team](#working-as-a-team)
  - [One project per team](#one-project-per-team)
  - [Schemas: separate copies of your data](#schemas-separate-copies-of-your-data)
  - [Deploying](#deploying)
- [Running Tests Against Supabase (Optional)](#running-tests-against-supabase-optional)
- [Common Mistakes](#common-mistakes)
- [Troubleshooting](#troubleshooting)
- [Useful Resources](#useful-resources)

If you run into any difficulties following these steps, please post (in a non-private question) on Piazza.

# What is Supabase?

[Supabase](https://supabase.com) is a hosted [PostgreSQL](https://www.postgresql.org/) database with a web dashboard. **Hosted** means Supabase runs the database server for you in the cloud: you don't install anything, and your whole team, as well as your deployed app, can connect to the same database from anywhere.

Supabase also offers user sign-in, file storage, and a web API, but the GameNite starter code only uses the database.

## Why use a database at all?

By default, the GameNite server keeps everything in memory, using Keyv's built-in `Map`. That is fast and needs no setup, but:

- every time the server restarts, every user, thread, and game you created is gone;
- each teammate's server has its own separate data, so you can't see each other's test threads or games;
- a deployed server loses its data whenever the hosting service restarts it, which free hosting services do often.

A database fixes all three. Supabase writes your data to disk on its servers, so it survives restarts, and every server that connects to the same database sees the same data.

## How GameNite uses Supabase

GameNite's services never talk to the database directly. They call **repositories**, such as `UserRepo` and `ThreadRepo`, which are defined in `server/src/repository.ts`:

```ts
export const ThreadRepo = createRepo<ThreadRecord>("thread");
```

For example, when a user creates a thread, `createThread` in `server/src/services/thread.service.ts` stores it like this:

```ts
const id = await ThreadRepo.add(thread);
```

When the server starts, `configureDatabase()` in `server/src/database.ts` decides where every repository keeps its data:

- If the `SUPABASE_DB_URL` environment variable is set, each repository becomes a **table** in your Supabase database, through the Keyv PostgreSQL adapter ([`@keyv/postgres`](https://keyv.org/docs/storage-adapters/postgres/)).
- Otherwise, everything stays in memory, as before.

The code in the services is the same either way, because repository methods were always `async`. Under the hood, each repository method becomes one SQL query:

| Repository method      | SQL query it runs (roughly)                                    |
| ---------------------- | -------------------------------------------------------------- |
| `ThreadRepo.get(id)`   | `SELECT * FROM gamenite_dev.thread WHERE key = $1`             |
| `ThreadRepo.getMany(ids)` | `SELECT * FROM gamenite_dev.thread WHERE key = ANY($1)`     |
| `ThreadRepo.add(thread)` / `set(id, thread)` | `INSERT INTO gamenite_dev.thread (key, value) VALUES ...` (or update the row if the key already exists) |
| `ThreadRepo.getAllKeys()` | `SELECT key, value FROM gamenite_dev.thread WHERE key LIKE 'keyv:%'` |
| `ThreadRepo.clear()`   | `DELETE FROM gamenite_dev.thread WHERE key LIKE 'keyv:%'`      |

(`gamenite_dev` is the **schema**: a named group of tables inside the database. You'll pick its name in step 3.)

## In-memory storage vs. Supabase

|                                 | In-memory (default)                       | Supabase                                      |
| ------------------------------- | ----------------------------------------- | --------------------------------------------- |
| **Setup**                       | None                                      | About 10 minutes, once per team               |
| **After a server restart**      | All data is gone; example data is re-added | Everything is still there                     |
| **Shared with teammates**       | No                                        | Yes, if you use the same project and schema   |
| **Works for a deployed app**    | Data is lost on every restart             | Yes                                           |
| **Speed**                       | Instant                                   | Each query travels over the network (tens of milliseconds) |
| **Tests**                       | Used by default                           | Optional (see [below](#running-tests-against-supabase-optional)) |

## What's free?

Supabase's Free plan is more than enough for the course project. As of December 2026, it includes:

- a 500 MB database for each project (GameNite's data takes up a tiny fraction of that);
- 5 GB of data transfer per month;
- up to 2 active free projects per account;
- as many team members as you like;
- no credit card.

There are two catches:

1. **Free projects are paused after 1 week without use.** A paused project refuses all connections until someone opens it in the Supabase dashboard and restores it, which takes a few minutes. Check on your project the day before a demo.
2. **Free projects have no automatic backups.** If you delete data in the dashboard, it is gone for good.

You don't need the Pro plan ($25/month). See [Supabase pricing](https://supabase.com/pricing) for the current limits.

# Setting Up Supabase

Only **one person per team** needs to do steps 1 and 2. **Everyone** on the team does steps 3 and 4.

## Step 1: Create a project

1. Go to [supabase.com](https://supabase.com) and sign up. Signing in with GitHub works.
2. If you're asked to create an organization, choose the **Free** plan. Naming it after your team makes it easy to find later.
3. Click **New project** and fill in:
   - **Project name**: anything, for example `gamenite-team-42`.
   - **Database password**: click **Generate a password**, or choose one with only letters and digits.
   - **Region**: one close to you, for example East US.
4. Click **Create new project** and wait a minute or two while Supabase sets it up.

> **Important:** Save the database password somewhere safe, such as a password manager. Supabase never shows it again. If you lose it, you can reset it, but everyone on your team will have to update their `server/.env` file.

## Step 2: Copy the connection string

A **connection string** is a single line of text that tells the server where your database is and how to log in to it.

1. On your project's page, click **Connect** at the top.
2. Choose **Transaction pooler** as the connection method.
3. Copy the connection string. It looks like this:

   ```
   postgresql://postgres.abcdefghijklmnopqrst:[YOUR-DATABASE-PASSWORD]@aws-0-us-east-2.pooler.supabase.com:6543/postgres
   ```

   Always copy it from the dialog instead of typing it yourself: the host name (the `aws-0-us-east-2.pooler.supabase.com` part) can't be worked out from your region alone.

The Connect dialog offers several kinds of connection strings. Use the Transaction pooler one:

| Connection method      | Address                                    | Use it for GameNite?                                                                 |
| ---------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------- |
| **Transaction pooler** | `...pooler.supabase.com`, port `6543`      | **Yes.** It works on every network and can handle many servers at once.               |
| Session pooler         | `...pooler.supabase.com`, port `5432`      | Works, but allows only 15 connections at once for the whole project. Your team's laptops, a deployment, and test runs can use that up quickly. |
| Direct connection      | `db.<project-ref>.supabase.co`, port `5432` | No. It only works on networks with IPv6, and many home networks and hosting services don't have it. |

Each GameNite server opens at most 3 connections to the database, and the transaction pooler shares them efficiently between everyone who is connected.

## Step 3: Add the connection string to your server

Every teammate does this on their own computer.

1. Copy `server/.env.example` to a new file called `server/.env`. In VS Code you can copy and paste the file in the Explorer and rename the copy, or run this from the top-level folder of the repository:

   ```bash
   cp server/.env.example server/.env
   ```

2. Open `server/.env`. Remove the `# ` at the start of the last two lines and fill them in:

   ```
   SUPABASE_DB_URL=postgresql://postgres.abcdefghijklmnopqrst:MyPassword123@aws-0-us-east-2.pooler.supabase.com:6543/postgres
   SUPABASE_SCHEMA=gamenite_dev
   ```

   - In `SUPABASE_DB_URL`, replace the whole `[YOUR-DATABASE-PASSWORD]` placeholder, **including the square brackets**, with your database password.
   - `SUPABASE_SCHEMA` names the schema that holds GameNite's tables. It must use only lowercase letters, digits, and underscores. Use the same name as your teammates if you want to share data (see [Schemas](#schemas-separate-copies-of-your-data)).

{: .warning }
The connection string contains your database password. `server/.env` is listed in `.gitignore`, so git won't commit it, but never paste the connection string into your code, a commit, Piazza, or a group chat: anyone who has it can read and delete all of your team's data. If it leaks, click **Connect**, then **Reset database password**, and have everyone update their `server/.env`.

## Step 4: Start the server

From the top-level folder of the repository, run:

```bash
npm run dev
```

Look for these lines in the output from the server:

```
[server] Database: Supabase database at aws-0-us-east-2.pooler.supabase.com (schema "gamenite_dev")
[server] Server is running on port 8000
```

If you see `Database: in-memory storage (data is lost when the server stops)` instead, the server didn't find your settings: see [Troubleshooting](#troubleshooting).

The first time a server uses a schema, it creates the tables and fills them with the example users, threads, and games. After that, the server keeps whatever data is already there.

**Try it out:**

1. Open <http://localhost:4530> and log in as `user1` with password `pwd1111`.
2. Create a new thread.
3. Stop the server with Ctrl+C, then run `npm run dev` again.
4. Your thread is still there. With in-memory storage, it would have disappeared.

# Looking at Your Data

The Supabase dashboard lets you look at your tables the way the server sees them. This is very useful for debugging: if a feature doesn't work, you can check whether the data was actually saved.

## Table Editor

1. In the Supabase dashboard, click **Table Editor** in the left sidebar.
2. The schema menu at the top of the table list shows `public` at first. Change it to your schema, for example `gamenite_dev`. (The `public` schema is empty: GameNite never uses it.)
3. You'll see one table for each repository: `auth`, `chat`, `comment`, `game`, `init`, `message`, `thread`, and `user`.

Every table has the same two columns, because Keyv is a key-value store:

| Column  | What it holds                                                    | Example                                                  |
| ------- | ---------------------------------------------------------------- | -------------------------------------------------------- |
| `key`   | `keyv:` followed by the record's ID                              | `keyv:059102d4-199e-4b25-a6a9-f6ea6d6e13ae`               |
| `value` | The record as JSON text, wrapped in `{"value": ...}`             | `{"value":{"title":"Hello","text":"...","createdAt":...}}` |

This is the same idea as the `Map` from the Keyv tutorial: one table per map, one row per key.

> **Note:** You don't need to create tables in Supabase yourself. If you add a new repository, for example `createRepo<ScoreRecord>("score")`, the server creates a `score` table the first time it uses it. Table names are lowercased, so a repository named `"gameHistory"` gets a table named `gamehistory`.

> **Note:** The `init` table has a single row, `keyv:is_initialized`. It tells the server that the example data has already been added to this schema. If you delete that row and restart the server, it **erases every table in the schema** and adds the example data again.

You can also edit and delete rows in the Table Editor, but be careful: the server doesn't check data you type in by hand, and the Free plan has no backups.

## SQL Editor

Because the `value` column is JSON text, you can use PostgreSQL's [JSON operators](https://www.postgresql.org/docs/current/functions-json.html) to read individual fields. Click **SQL Editor** in the left sidebar, paste a query, and click **Run**.

All users:

```sql
select
  value::jsonb -> 'value' ->> 'username' as username,
  value::jsonb -> 'value' ->> 'display'  as display
from gamenite_dev.user;
```

The five newest threads:

```sql
select
  value::jsonb -> 'value' ->> 'title'     as title,
  value::jsonb -> 'value' ->> 'createdAt' as created_at
from gamenite_dev.thread
order by created_at desc
limit 5;
```

How to read these queries:

- `value::jsonb` turns the text in the `value` column into JSON.
- `-> 'value'` gets the record out of the `{"value": ...}` wrapper.
- `->> 'title'` gets the `title` field as text.

Replace `gamenite_dev` with your own schema name.

> **Note:** The SQL Editor runs your queries as the database administrator, so `delete`, `update`, and `drop` statements take effect immediately and can't be undone. Stick to `select` unless you're sure.

The [Keyv tutorial]({{site.baseurl}}/tutorials/week2-keyv#when-keyv-is-not-enough) lists things that key-value stores can't do well, such as search and sorting. The queries above show that PostgreSQL itself can do them. GameNite's repositories still load records and filter them in TypeScript. If your project needs more than that, talk to your TA before you change the repository layer.

# Working as a Team

## One project per team

Your team only needs one Supabase project.

- **To connect a server**, a teammate only needs the connection string with the password. Share it privately, for example in a direct message or a password manager, never in the repository or a public channel.
- **To use the dashboard** (Table Editor, SQL Editor), a teammate needs to be a member of the organization. The person who created the project opens the organization's **Team** settings and invites the others by email. The **Developer** role is enough: it gives full access to the data but can't change project settings. Invites expire after 24 hours.

## Schemas: separate copies of your data

A **schema** is a named group of tables inside a database, a bit like a folder. GameNite puts all of its tables in the schema named by `SUPABASE_SCHEMA`, so one Supabase project can hold several independent copies of GameNite's data. Servers with the same `SUPABASE_DB_URL` and `SUPABASE_SCHEMA` share the same data, and servers with different schemas never see each other's data.

A setup that works well for most teams:

| Schema                     | Used by                          | Why                                                                      |
| -------------------------- | -------------------------------- | ------------------------------------------------------------------------ |
| `gamenite_dev`             | Everyone, during development     | Shared test data, so you can see each other's threads and games          |
| `gamenite_alice` (your name) | Just you                        | A sandbox for risky changes, or for starting over without bothering anyone |
| `gamenite_prod`            | Only the deployed app            | Real data that nobody resets                                             |

To start over with fresh example data, just switch to a new schema name in your `server/.env` and restart the server.

> **Note:** Don't set `SUPABASE_SCHEMA` to `public`. Supabase makes tables in the `public` schema reachable through its web API, which is meant for apps that talk to Supabase straight from the browser. Keeping GameNite's tables in their own schema means only your server can reach them.

**Changing the shape of a record.** Data in a shared schema outlives your code. If you change a record type in `server/src/models.ts`, for example by adding a required field to `ThreadRecord`, rows saved by the old code won't have that field. Either write code that handles the old shape, or tell your team and switch everyone to a new schema.

## Deploying

On your hosting service (for example, Render), set two environment variables in the service's settings instead of uploading a `.env` file:

```
SUPABASE_DB_URL=<the same transaction pooler connection string>
SUPABASE_SCHEMA=gamenite_prod
```

Two things to keep in mind:

- Use the **Transaction pooler** string. Many hosting services, including Render's free plan, can't reach the direct connection.
- A deployed app with no visitors still lets the Supabase project go idle. If nobody uses the project for a week, Supabase pauses it and the deployed app stops working until someone restores the project in the dashboard.

# Running Tests Against Supabase (Optional)

By default, the server tests use in-memory storage, even if you set up `server/.env`. Keep it that way for everyday work: the tests run in about a second and don't need the network.

To check that your code also works with a real database, set `TEST_SUPABASE_DB_URL` to a connection string when you run the tests. On macOS or Linux:

```bash
TEST_SUPABASE_DB_URL="postgresql://postgres.abcdefghijklmnopqrst:MyPassword123@aws-0-us-east-2.pooler.supabase.com:6543/postgres" npm test -w=server
```

In Windows PowerShell:

```powershell
$env:TEST_SUPABASE_DB_URL="postgresql://postgres.abcdefghijklmnopqrst:MyPassword123@aws-0-us-east-2.pooler.supabase.com:6543/postgres"
npm test -w=server
```

Things to know:

- The tests **delete and recreate all of their data before every test**. They only use schemas named `gamenite_test_1`, `gamenite_test_2`, and so on (one for each test worker), so they never touch `gamenite_dev` or `gamenite_prod`. Even so, a separate throwaway Supabase project is the safest choice.
- Expect them to take much longer, around 30 to 60 seconds, because every test makes many trips over the network.

# Common Mistakes

- **Leaving the square brackets around the password**
  The placeholder is `[YOUR-DATABASE-PASSWORD]`. Replace all of it, brackets included: `...:MyPassword123@...`, not `...:[MyPassword123]@...`.

- **Using the Direct connection or Session pooler string**
  Use the **Transaction pooler** string, with port `6543`.

- **Looking at the `public` schema in the Table Editor**
  The tables are in the schema named by `SUPABASE_SCHEMA`. Switch the schema menu to it.

- **Committing `server/.env` or pasting the connection string into code**
  It contains your database password. If it leaks, reset the password.

- **Changing a record type without telling your team**
  Old rows in a shared schema keep their old shape. Handle both shapes, or move everyone to a new schema.

- **Forgetting that free projects pause**
  If nobody has used the project in a week, restore it in the dashboard before your demo.

# Troubleshooting

If the server can't reach the database, it stops right away and prints an error that says what went wrong. Here are the most common ones:

| The server says                                                                 | What's wrong                                                                     | How to fix it                                                                                   |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `Replace [YOUR-DATABASE-PASSWORD] in SUPABASE_DB_URL ...`                        | The placeholder is still in the connection string                                | Replace it with your database password                                                          |
| `password authentication failed` and `Remove the square brackets ...`             | The brackets from the placeholder are still there                                | Remove the `[` and `]`                                                                          |
| `password authentication failed`                                                  | The password is wrong                                                            | Check it, or reset it with **Connect** → **Reset database password** and update every `.env`    |
| `Tenant or user not found` or `no tenant identifier`                              | The user name is `postgres` instead of `postgres.<project-ref>`                  | Copy the Transaction pooler string from the Connect dialog again                                 |
| `max clients reached`                                                             | Too many servers are connected through the Session pooler                        | Switch to the Transaction pooler string (port `6543`)                                           |
| `ENOTFOUND` or `ENETUNREACH` for `db.<project-ref>.supabase.co`                   | You're using the Direct connection string on a network without IPv6              | Switch to the Transaction pooler string                                                         |
| `timeout`, `ETIMEDOUT`, or `ECONNREFUSED`                                         | The project is paused, or your network blocks the connection                     | Restore the project in the dashboard. If it isn't paused, try another network.                 |
| `SUPABASE_DB_URL is not a valid connection string`                                | The password contains characters like `#`, `/`, or `?`                           | Reset the database password to one with only letters and digits                                 |
| `SUPABASE_SCHEMA must be lowercase letters, digits, and underscores ...`          | The schema name has capital letters, dashes, or spaces                           | Use a name like `gamenite_dev`                                                                  |
| `Database: in-memory storage` even though you set up `.env`                       | The server didn't find your settings                                             | Make sure the file is `server/.env` (not the top-level folder), the `# ` is removed, and the names are spelled exactly |
| Your data shows up, but your teammate's doesn't                                    | You're using different projects or different schemas                             | Compare `SUPABASE_DB_URL` and `SUPABASE_SCHEMA` with your teammate                              |

# Useful Resources

- [Supabase: Connect to your database](https://supabase.com/docs/guides/database/connecting-to-postgres): the kinds of connection strings and when to use each
- [Supabase pricing](https://supabase.com/pricing): current Free plan limits
- [Supabase: Access control](https://supabase.com/docs/guides/platform/access-control): team roles and invites
- [PostgreSQL: JSON functions and operators](https://www.postgresql.org/docs/current/functions-json.html): more ways to query the `value` column
- [Keyv PostgreSQL adapter](https://keyv.org/docs/storage-adapters/postgres/): the library that turns repositories into tables
- The "Storing data in Supabase" section of the GameNite `README.md`
