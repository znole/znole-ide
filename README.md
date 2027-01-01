<a href="https://ide.znolestudio.com/"><img src="assets/ide-hero.webp" alt="Znole IDE with PHP code and a food app running on a phone" width="100%"></a>

# Znole IDE

An app is more than its code. It also needs a phone to test on, an admin panel and a database, and these usually live in separate programs. Znole IDE puts them on one screen, so you see the whole app while you write it.

**[Open Znole IDE](https://ide.znolestudio.com/)** &nbsp; [Start inside a finished app](https://znolestudio.com/znole-tools/ide/?app=food) &nbsp; [Follow a guide](https://ide.znolestudio.com/build/)

## One tap, traced to the line that caused it

An order for three plates is placed and one plate is charged. There is no error and no warning. X-Ray follows the tap through 40 lines of code and the three rows they changed, and arrives at the line where the quantity was never multiplied. Every figure in the film comes from the running app.

https://github.com/user-attachments/assets/f5bfbe29-11f0-4e2b-8cc7-dbcf86b362cf



## Order on the phone, read it in the table

<img src="assets/ide-order.webp" alt="An order being placed on the phone, beside the code, the admin panel and the dishes table" width="100%">

The customer side, the shop side and the data stand next to each other. Place an order and it appears in the admin panel. Under it, the new row lights up in the table.

## X-Ray shows what one tap really did

<img src="assets/ide-xray.webp" alt="X-Ray listing the files and lines that ran and the queries they sent" width="100%">

Press a button on the phone and X-Ray lists the request, every file and line that ran, each query with its time, and the rows that changed. Click a line to jump to it. There is nothing to add to your code, and no log statements to remove later.

Reading someone else's project becomes a different exercise: press the button you are curious about and start at the line it lands on.

## Safety reads the project before a stranger does

<img src="assets/ide-safety.webp" alt="The Safety list with one point that still needs a change" width="100%">

Safety goes through the mistakes that are found most often in web apps. When something needs a change, it names the file and the line and says how to correct it.

| It looks for | The correction it points to |
| --- | --- |
| Values never become part of a database query | `prepare()` with `?`, and the value goes to `execute()` |
| Text from visitors is cleaned before it is shown | `htmlspecialchars()` before every `echo` |
| Signed-in actions ask for a one-time token | A hidden field, compared with `hash_equals()` |
| Prices come from the database, not from the phone | Take the id and the quantity, read the price yourself |
| Admin pages ask for a password | The login check runs before anything else in the file |
| The admin password is set | A hash made with `password_hash()` |
| Wrong passwords are limited | Count them per address and pause after five |
| A customer sees only their own orders and details | Search by a secret code, or add the customer to `WHERE` |
| Uploaded files are checked | Read the real type with `finfo` and give the file a new name |
| Passwords are stored as a hash | `password_hash()` and `password_verify()`, never md5 or sha1 |
| Data and settings files cannot be opened from outside | A `.htaccess` rule, or a folder outside the public one |
| No secret key is in the code visitors receive | The server calls the service, the page never holds the key |

It finds the usual mistakes. It does not prove that an app is safe, and an app that takes real payments still deserves a human review.

## What runs here

| | |
| --- | --- |
| Runs | PHP with a MySQL style database, HTML, CSS, JavaScript, TypeScript, React, Tailwind and npm packages for the front end |
| Does not run | Node.js servers, Next.js, Vue, Python, Java and native phone apps |
| Your project | Isolated, with its own files and database. Only your account can open it |
| Taking it with you | Download everything as a ZIP. The code is yours |

## Build one tonight

Each guide has the full code, and every file was run in Znole IDE before it was published.

| Guide | What it teaches |
| --- | --- |
| [Food ordering app](https://ide.znolestudio.com/build/food-ordering-app/) | A menu, an order form and a kitchen page that moves each order along |
| [Appointment booking](https://ide.znolestudio.com/build/appointment-booking-app/) | One line in the database that makes a double booking impossible |
| [Secure login](https://ide.znolestudio.com/build/php-login-system/) | Hashed passwords, a limit on wrong tries and safe sessions |
| [Admin panel](https://ide.znolestudio.com/build/admin-panel/) | Add, edit, delete, search and page through products |
| [Attendance](https://ide.znolestudio.com/build/attendance-app/) | Mark a class present and read the month at a glance |
| [Contact form](https://ide.znolestudio.com/build/contact-form/) | Messages that arrive, and a form that robots cannot flood |
| [To-do app](https://ide.znolestudio.com/build/to-do-app/) | The first app worth building, done properly |
| [Expense tracker](https://ide.znolestudio.com/build/expense-tracker/) | Totals by category that always add up |
| [Quiz app](https://ide.znolestudio.com/build/quiz-app/) | Questions, a score and a result page |
| [Habit tracker in React](https://ide.znolestudio.com/build/react-habit-tracker/) | State, components and storage in TypeScript |

## Questions

**Is the source code of Znole IDE here?** No. This repository introduces the product and links to its guides. Znole IDE itself is not open source.

**Found a fault?** Open an [issue](https://github.com/znole/znole-ide/issues) with the steps that lead to it. Please send anything about security to info@znoletechnology.com instead.

---

[Znole](https://github.com/znole) &nbsp; [Znole Code](https://github.com/znole/znole-code) &nbsp; [Znole App Lab](https://github.com/znole/znole-app-lab)

A product of [Znole Studio](https://znolestudio.com/), a brand of Znole Technology Private Limited. Write to info@znoletechnology.com.
