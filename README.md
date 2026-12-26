# Cricket board simulation in Java

A desktop app that plays the office of the Bangladesh Cricket Board. A university project from 2022, built with JavaFX.

People sign in with their account, and the app opens the pages for their role:

| Role | Can |
|---|---|
| Admin | Create, edit, find and delete accounts, raise salaries, approve payments, view the budget |
| Finance officer | Create the monthly budget and view it |
| Player | Apply for leave, follow the application, update personal details |
| Team coach | Answer leave applications, track players' records |
| Sponsor | Create, view and delete advertisements, see payment details |

There is no database. Accounts, budgets and advertisements are Java objects, written to files in `Files/`.

**What it shows:** inheritance (every role extends an abstract `User`), object serialisation, and one FXML layout with its own controller for each screen.

## Run it

You need Java 8 with JavaFX, for example the "full" build of [Liberica JDK 8](https://bell-sw.com/pages/downloads/#jdk-8-lts).

```bash
java -jar dist/CricketBoard.jar
```

Start it from the project folder, because it reads `Files/Users.bin`. The first account is the admin with ID `12345` and password `asd`. To change the code, open the folder in NetBeans.

## Looking back

Passwords are stored as they are typed, and the app loads its data by deserialising whatever is in the file. In a real product I would hash the passwords and use a small database such as SQLite.

## Credits

Most of the source files name Ahnaf Tazwar as their author.
