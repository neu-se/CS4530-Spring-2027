---
layout: page
title: Individual Project 1
permalink: /assignments/ip1
parent: Assignments
nav_order: 1
---

# Individual Project 1

**Due Jan 27, 2027 5:00pm (ET)**

The individual and group projects for this course place you in the role of the
most recent hire at GameNite, an interactive application for people who like
playing, or commenting on, multiplayer strategy games. It recently received a
large investment thanks to its elevator pitch, "what if we had a version of
Twitch, but for correspondence chess?"

GameNite is a web application that consists of some code that runs in each
client's web browser, and also code that runs on a server. By the end of the
semester, you'll propose, design, implement, and test new features for our
project. We understand that some of you may have some web development
experience, but don't expect that most of you do. The goal of this first
project is to get you up to speed with our existing codebase and development
environment.

The objectives of this assignment are to:

- Get you familiar with the basics of TypeScript, VSCode, and the project
  codebase
- Get familiar with how REST API requests work
- Learn how to read and write code in TypeScript
- Learn how to write unit tests with Vitest
- Translate high-level requirements into code, and reason about design
  decisions

## Changelog

- No changes yet.

## 1. Getting Started

Pawtograder is our course platform for individual projects and the final group
project. Before you can work on these, you need to connect your accounts.

For detailed instructions with screenshots, see the
[Pawtograder Student Guide](https://docs.pawtograder.com/students/intro).

1. Log in to Pawtograder at
   [khoury.pawtograder.com](https://pawtograder.khoury.northeastern.edu) using
   your Northeastern credentials (click "Continue with Microsoft").
2. Connect your GitHub account: when prompted, click "Sign in with GitHub" and
   authorize Pawtograder.
3. Accept the organization invitation: click "Open GitHub Organization
   Invitation" and accept using your GitHub account.

💡 Already have a GitHub account? Use your existing account! This keeps all
your coursework visible on your profile if you choose to make repositories
public later.

🔄 Already have Pawtograder linked to GitHub from CS 2100 or CS 3100? You'll
still need to complete the steps above to enroll in the CS4530 GitHub
organization in Pawtograder (skipping step 2).

⚠️ Course not showing up? Enrollments sync automatically every hour. If you
just registered, wait an hour and try again. If it still doesn't appear,
contact your instructor.

⚠️ If you run into problems with SAML identity (or if your identity is already
linked to an older GitHub account), first unlink the older GitHub account from
the NEU organization (or remove your Northeastern email address from it), and
then add your Northeastern email to the correct GitHub account. After that you
should be able to accept an invitation. Your instructor can send you a fresh
invitation.

### 1.1. Prerequisites

You'll need to start by
[setting up your development environment]({{site.baseurl}}/tutorials/week1-getting-started),
including node.js and npm.

Next, make sure you have used Git to clone the starter code. This code is
divided into 3 main directories: `client`, `server`, and `shared`. These are
connected in a single
[NPM workspace](https://docs.npmjs.com/cli/v7/using-npm/workspaces), but you
shouldn't have to worry much about what that means. If you are new to Git, you
may want to review
["Learning Basics of Git"]({{site.baseurl}}/Assignments/ip1/learning-github.md)
first! We expect all students to be able to use add/commit/push for their
work.

After that, follow these steps:

1. Navigate to the root directory of the repo.

2. Install the dependencies:

   ```
   ip1-me $> npm install
   ```

3. Start the server:

   ```
   ip1-me $> cd server
   server $> npm run dev
   ```

   You should then be able to visit <http://localhost:8000> and get a message
   that tells you that you should be looking elsewhere for the Vite frontend.

4. **Leave `npm run dev` running in the `./server` directory for the next
   step.**

5. Open a new terminal window and start the [Vite](https://vite.dev/)
   development server using the following commands:

   ```
   ip1-me $> cd client
   client $> npm run dev
   ```

   This will give you a URL to go to, probably <http://localhost:4530/>. If
   you see a login page, then you're up and running. You can create a new user
   or use one of the four automatically-created username-password
   combinations: `user0/pwd0000`, `user1/pwd1111`, `user2/pwd2222`, or
   `user3/pwd3333`.

By default, the server keeps all of its data in memory, so everything resets
when the server restarts. That's all you need for this assignment. GameNite
can also store its data in a [Supabase](https://supabase.com) (PostgreSQL)
database; the "Storing data in Supabase" section of the README explains how,
if you're curious. You'll use this later in the semester.

### 1.2. Understanding "The Server"

The code in the `server` directory is all TypeScript that is intended to be
run on a web server. It's built on top of [express](https://expressjs.com/), a
library used to create programs that accept and respond to HTTP requests.
Express can do a lot of things, but we're only using it to send and receive
chunks of JSON-formatted data (line 17 of `server/src/app.ts` tells the
Express library to behave that way).

#### HTTP GET Requests

Your web browser makes one kind of HTTP request, a GET request, whenever you
type in a URL and hit ENTER. If you go to
<http://localhost:8000/api/thread/list> while the server is running, you will
see a bunch of JSON-formatted data. Line 35 of `server/src/app.ts` causes the
request to that URL to be sent to the `getList` controller, which is just a
function that is defined in `server/src/controllers/thread.controller.ts`.

HTTP GET requests are supposed to just look up information. It is considered
bad behavior if an HTTP GET request changes anything about the state of the
world. (Creating a new account on a website, updating a password, sending a
chat message, and deleting a Google doc are all examples of changes to the
state of the world; HTTP GET shouldn't be able to trigger any of these
changes.) In the context of GameNite, an HTTP GET request shouldn't add a new
comment, or create a new post, or initialize a new game.

#### HTTP POST Requests

An HTTP POST request, on the other hand, sends information to a server and
receives information in return; it may change things about the state of the
world. You can make POST requests from the command line with a tool like
[cURL]({{site.baseurl}}/tutorials/week1-apirequests). If you run this cURL
command while the server is running, it will make a new post that you can see
if you go to the website's frontend.

```
curl --location 'localhost:8000/api/thread/create' \
--header 'Content-Type: application/json' \
--data '{
    "auth": {
        "username": "user3",
        "password": "pwd3333"
    },
    "payload": {
        "title": "New Post",
        "text": "Text goes here"
    }
}'
```

Line 34 of `server/src/app.ts` causes this request to be sent to the
`postCreate` controller, which is also just a function defined in
`server/src/controllers/thread.controller.ts`.

#### Other HTTP Requests

There is a whole
[vocabulary of HTTP requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods),
but the most important two for this class are GET and POST.

### 1.3. Understanding "The Client"

The code in the `client` directory is mostly TypeScript that is intended to be
run in a web browser. But web browsers don't know how to run TypeScript, they
only know how to run JavaScript. While you're working on a project, it's
important to be able to look at what your code is doing in a web browser, and
when you're done working on your project, all your code needs to be turned
into a form that can get shipped to a web browser.

GameNite uses [Vite](https://vite.dev/) for this. Vite is a _build tool_: you
use it to preview the website you're building, and you use it to build the
final website that you ship to users.

### 1.4. Shared Code

The TypeScript types in the `shared` directory are used by both the client and
the server. The data sent by the HTTP POST request to create a post has the
TypeScript type `WithAuth<CreateThreadMessage>`, which, if you look at
`shared/src/auth.types.ts` and `shared/src/thread.types.ts`, you can see
expands to this TypeScript interface:

```ts
type TypeOfPostRequest = {
  auth: {
    username: string;
    password: string;
  };
  payload: {
    title: string;
    text: string;
  };
};
```

The client can use the `WithAuth<CreateThreadMessage>` type to ensure that it
is sending a message with the right structure to the server. Because these
types are described with [zod](https://zod.dev/) schema validators, the server
can use the same code to check that it received something with the right
structure. (Usually the server gets things sent by the client, but as we saw,
you can also use cURL to send random nonsense to the server. The server can't
trust anything about the structure of information it receives from an HTTP
request!)

### 1.5. Testing

Unit tests for the server are in `server/tests/**/*.spec.ts` and next to the
code they test in `server/src/**/*.spec.ts`. These are written in
[Vitest](https://vitest.dev/), a tool discussed in one of the first two
lectures. (If you've used Jest, you should be good to go: Vitest is designed
to be very similar.)

You can test the server by going to the `server` directory and running
`npm run test`. It can be very helpful to have tests constantly re-running
whenever you edit code, which you can do by running `npx vitest`.

## 2. Recommendations When Working on the Project

1. Open the client application in a browser and interact with it. While
   interacting, monitor the "Network" tab (the precise name may depend on the
   browser) in your browser's developer tools. This tab will give you
   information about the HTTP requests the client sends to the server. The
   HTTP requests will contain URIs in their headers. You can use this
   information to understand the endpoints in the server.
2. Make sure VS Code is set up as described in the development environment
   tutorial, with ESLint, TypeScript, and Prettier installed. Our ESLint setup
   encodes very specific style rules, and if you do not have VSCode lint
   feedback enabled you will have to deal with an avalanche of errors when you
   first lint your code.
3. Do not wait until the last minute to run `npm run lint` and `npm run check`
   to check for linter and TypeScript errors!
4. Follow the [debugging policy]({{site.baseurl}}/policies/debugging/) to help
   in the debugging process.
5. Frequently add and commit changes with git. This saves your changes and
   makes it easy to go back to a state where most tasks were complete.

## 3. Project Submission

You will submit your code by pushing the final version into your repository
(add/commit/push). In this assignment, you should only be making, committing,
and pushing changes to the `main` branch of your repository. Be sure to check
that the correct version is submitted before the deadline.

You will submit the written responses for Task 1 and the written responses and
cURL commands for Task 3 in the `responses.md` file provided in your repo.
Your code is already submitted to your project's GitHub repo on Pawtograder.

We will review your submission from Pawtograder, and grades and feedback will
be provided on Canvas.

### TypeScript, ESLint, Vitest, and Configuration Files

The GitHub project contains a number of configuration files you **may not
modify**: `package.json`, `package-lock.json`, `.prettierrc`, `tsconfig.json`,
`vitest.config.mjs`, and `vite.config.mjs` are configuration files, as is
everything in the `.github` directory. If you change any of these files, take
care to change them back; the list of changes in the feedback PR should not
show any changes to these files. You also may not include `eslint-disable`
commands to disable ESLint's checks in your final submission.

The code you submit must pass GitHub's automatic checks, which mostly just
amount to the TypeScript typechecker, the ESLint linter, Prettier, and the
tests. You can run these yourself like this:

```
ip1-me $> npm run check
ip1-me $> npm run lint
ip1-me $> npx prettier --check .
ip1-me $> npm run test -w=server
```

When you push your code to GitHub, you can see the status icon for your most
recent submission. It's initially a yellow circle, like this:

![image]({{site.baseurl}}/Assignments/ip1/github-ci.png)

After the tests run, this will turn into a red ❌ or a green ✅. Clicking on
the icon will let you see details of the tests we ran.

The Actions tab on GitHub has the results of previous runs.

![image]({{site.baseurl}}/Assignments/ip1/ActionsTab.png)

Every push to `main` is submitted and graded, even if some of the checks fail.
A red ❌ still matters, though: it means your code has a problem that will
cost points (see below), so check the details and fix it.

After your submission, you will be able to check feedback from the autograder
using "Test Assignment" -> "Click on commit". It will show you feedback on
your submission.

**Up to 25% of your total grade on the assignment may be deducted for CI
failures (5% for Prettier failures, 10% for TypeScript failures, and 10% for
ESLint failures). In severe cases we may decline to grade your assignment
entirely. Give yourself sufficient time to find and fix any errors.** ESLint
_warnings_ do not cause CI to fail and will not automatically lead to a
deduction, but it is bad practice to have lots of console statements in your
code, and this can lead to a point deduction if it makes it hard for a TA to
understand your code.

## 4. Implementation Tasks

### Task 1: Othello

Try to start a game of Othello in the development server. (Log in as two
different users in two different windows; a private or incognito window works
well for the second user.) You should observe that other games work, but
Othello does not! To make Othello work on GameNite, you'll need to fill in the
missing implementation in `server/src/games/othello.ts`.

Places to look for guidance:

- The type specification for a game implementation in
  `server/src/games/gameLogic.ts` explains what each unimplemented function
  does.
- The types of Othello in `shared/src/games/othello.types.ts` explain in
  detail how the game is intended to work: the starting board, how moves flip
  discs, what happens when a player has no legal moves, and when the game
  ends. **Read these comments carefully. They are the rules you are
  implementing.**
- The implementations of Nim, Guessing Game, and Tic-Tac-Toe in the directory
  `server/src/games` may be a helpful basis for comparison.
- The provided test file `server/src/games/othello.spec.ts` can help you
  reason about the expected behavior of Othello.

A reference implementation is available at **TBD**. You'll need to create an
account (or two) to use this reference implementation.

Othello is a bigger game than Tic-Tac-Toe. Before you start writing code,
think about how to break the problem into smaller pieces. For example: how do
you find the discs a move would flip in one direction? In all eight
directions? How do you find every legal move for a player? Each of these is a
good candidate for a helper function, and each helper is something you can
test on its own.

Once your implementation works, the provided frontend lets you play complete
games in the browser: legal moves are marked with small dots, and a message
under the board shows the result when the game ends. You'll improve this
frontend in IP2.

**Until the game is implemented, the given tests will fail. You are required
to get all those tests to pass. You are free to add new tests but you cannot
change the existing tests.**

**Design question.** In Othello, a player sometimes has no legal moves. Our
version handles this by passing automatically: the turn goes back to the
player who just moved. Answer the Task 1 question in `responses.md`, which
asks you to make the case for a different design, where the player must send
an explicit "pass" move, and to work out what that design would change in the
types, the game logic, the tests, and the user interface.

This task is worth 25 points:

- 15 points will be assigned automatically based on passing our test suite
- 7 points will be assigned by TAs manually checking for issues with
  [code style]({{site.baseurl}}/policies/style/). Take care to document any
  helper functions you include.
- 3 points for your answer to the design question in `responses.md`

### Task 2: Tests for Tic-Tac-Toe

The purpose of this part of the assignment is to get used to writing Vitest
tests. _(AI autocompletion tools are quite good at writing tests, and you'll
have a chance to try this out later in the class. If you have AI
autocompletion enabled for this task, you are violating the course's
[AI policy]({{site.baseurl}}/policies/ai) and risking a failing grade, and in
addition, this task will be exceptionally pointless and boring.)_

Write tests for Tic-Tac-Toe in the file `server/src/games/ticTacToe.spec.ts`.
Your tests should achieve full branch coverage on the current implementation
of Tic-Tac-Toe: when you run `npm run test` in the `server` directory, Vitest
should report no "Uncovered Line #s" in `src/games/ticTacToe.ts`. (You can
also open the `index.html` file in the `coverage` folder that Vitest creates
when you run `npm run test`, which provides an easily readable coverage
report.) There are other parts of the application that don't have full
coverage, but you only need to worry about coverage of the `ticTacToe.ts`
implementation.

Make sure to look at the tests for Nim and Guessing Game; they will provide an
excellent guide.

This task is worth 20 points:

- 5 points for having tests that reasonably test the functions in the
  implementation
- 5 points for following the format and style of the Nim and Guessing Game
  tests
- 6 points for achieving full branch coverage for `ticTacToe.ts` (3 points for
  90%+ branch coverage)
- 4 points for your tests working against some of our custom "mutants":
  versions of `ticTacToe.ts` that we wrote. Some mutants have bugs, and your
  tests should fail on them (3 points, based on how many buggy mutants your
  tests catch). Others are correct but written differently from the provided
  implementation, and your tests should pass on them, which shows they aren't
  overspecified (1 point).

**The mutants only run if all of your Tic-Tac-Toe tests pass against the
provided `ticTacToe.ts`.** If any of your tests fail, you get no mutant
points.

### Task 3: Exposing Errors in the User Service

There are several problems with the User service for GameNite. In the
remainder of this assignment, you will begin addressing them.

GameNite never stores your actual password. When you sign up, the server
stores a _salted hash_ of your password: a scrambled value that the server can
use to check a password you type in, but that can't be turned back into the
password directly. Even so, password hashes must be kept secret. Anyone who
gets a copy of a hash can try billions of guesses offline, without the server
ever noticing, until one of them produces the same hash.

The first and most glaring problem is that some of the functions, despite
claiming to return `SafeUserInfo` objects, actually return password hashes,
which are then passed on to the controller and returned. REST API calls should
never expose password hashes in their responses like this!

1. Investigate the five User REST API endpoints listed in the README, the User
   controller in `server/src/controllers/user.controller.ts`, and the User
   service in `server/src/services/user.service.ts`, to find at least one way
   of exposing password hashes through the API. In `responses.md`, include a
   cURL command that results in the User API returning password hashes.

2. It's quite embarrassing that these bugs exist despite the user service
   having 100% test coverage! Here's your chance to do test-driven
   development. **First**, improve existing tests and/or add new tests so that
   the test suite actually fails (as it should!) on the current
   implementation. The User record's `userId` (a random id, not the username)
   and the `password` hash should never be exposed through REST API endpoints,
   and the tests should account for this requirement. **Second**, modify the
   user service so that it passes the new tests.

3. In `responses.md`, briefly explain why TypeScript allowed a
   `SafeUserInfo`-returning service function to include a `password` field
   despite `SafeUserInfo` having no `password` field.

4. **Challenge**: there's another definite bug in the user service that's a
   little more difficult to find, but that could potentially represent a
   security issue. Identify the bug, include a cURL command that demonstrates
   it in `responses.md`, explain why the cURL command demonstrates something
   bad happening, create a failing test, and fix the bug. (This is just worth
   2 points. Don't get stuck here and neglect the other tasks!)

This task is worth 20 points: 6 points for each of subparts 1-3 and 2 points
for subpart 4.

### Task 4: Creating an Auth model

There are two connected issues with the User model:

1. The user service frequently retrieves _every_ user record (using the
   `getAllUsers()` helper) and loops through them to find the one record that
   matches a specific username.
2. Storing authentication information like a password hash alongside user
   profile information like a display name is not a great design: it can make
   accidental leaks like the ones we've encountered more likely!

These aren't totally connected problems, but we can solve them together. The
file `server/src/repository.ts` defines a repository for each kind of record
GameNite stores. You've already seen `UserRepo`, which maps user IDs to
`UserRecord`s. It also defines an `AuthRepo` that the user service doesn't use
yet, which you will use to maintain a mapping from valid **usernames** to
`AuthRecord`s. An `AuthRecord`, defined in `server/src/models.ts`, contains
the user ID that lets you look up profile information (like the display name)
for that user, along with the password hash.

Whenever you create a user, you'll continue to add a new record to `UserRepo`,
which gives that record a new, random user ID. You should modify `UserRecord`
to no longer contain a password hash, and ensure that the stored record does
not contain one. Additionally, when you create a user, you'll add an entry to
`AuthRepo` that maps the username to the `AuthRecord`. By using stored auth
records, you can find the user record associated with a username in two steps:
find the user ID using `AuthRepo`, and then find the user's record with that
ID in `UserRepo`.

To complete this part, you should:

- Remove the `password` field from `UserRecord`, and instead
- Maintain the property that whenever `await UserRepo.get(id)` gives you a
  record `user`, then `(await AuthRepo.get(user.username)).userId === id`.
- Avoid having any functions in `user.service.ts` that retrieve all user
  records in order to find one in particular.
- Ensure that all tests still pass and that the tests still provide total
  branch coverage for the User service (`user.service.ts`). You don't need to
  worry about coverage of other files.

This task is worth 20 points, which will be assigned by manual grading:

- 5 points for correctly modifying the User and Auth records
- 5 points for correctly updating documentation comments and documenting new
  functions
- 5 points for ensuring that the stored User records and stored Auth records
  stay in sync
- 5 points for ensuring that there are no functions that retrieve all users in
  order to find one in particular

### Task 5: Refactoring the Auth model

The purpose of this part of the assignment is to get your fingers comfortable
with the functionality that TypeScript provides, and comfortable with seeing
"red squiggly" errors in VSCode and then fixing them. _(Again: if you use AI
autocompletion on this part, you are doing nothing but interfering with your
own learning.)_

**Suggestion:** if you haven't added and committed your code with Git yet, you
should do so now. This task has you making a lot of changes, and it may be
helpful to be able to quickly go back to the code before you started making
changes.

You now have two different types of code mixed up in `user.service.ts`: code
primarily concerned with authentication, and code primarily concerned with the
user's personal data. In this part, your goal is to move the following
elements from `user.service.ts` to a new file,
`server/src/services/auth.service.ts`:

- All uses of `AuthRepo` (after this task, `auth.service.ts` should be the
  only service that imports `AuthRepo`)
- All uses of `hashPassword()` and `verifyPassword()` (after this task,
  `auth.service.ts` should also be the only service that imports from
  `server/src/password.ts`)
- `resetStoredAuth()`
- `getUserByUsername()`
- `checkAuth()`
- `enforceAuth()`

The following should stay in `user.service.ts`:

- `disallowedUsernames` (which should not be exported)
- `populateSafeUserInfo()`
- `createUser()`
- `getUsersByUsername()`
- `updateUser()`
- `resetStoredUsers()`

You can add additional exported functions to `auth.service.ts` if needed.
You'll need to create at least one other helper function to create and/or
update `AuthRecord` records, and call those helper functions within
`user.service.ts`. These helpers should take the user's plain password and
hash it themselves, so that `user.service.ts` never handles password hashes.

Moving these functions will break a lot of other parts of the server, but
using TypeScript, the linter, and your tests, it should not be too arduous to
find what broke and fix it.

This task is worth 15 points:

- 6 points for all the functions ending up in their correct files as described
  above
- 5 points for tests passing and for `user.service.ts` and `auth.service.ts`
  still having 100% branch coverage (minus 1 point for each missing
  coverage-percentage, but no negative points, and zero points if any tests
  fail or if TypeScript checks fail because of the refactor). Don't worry
  about coverage in any other files.
- 4 points for all functions having correct
  [code style]({{site.baseurl}}/policies/style/) and documentation

## 5. Grading Summary

The assignment as a whole is worth 100 points.

- Task 1: 25 points
- Task 2: 20 points
- Task 3: 20 points
- Task 4: 20 points
- Task 5: 15 points