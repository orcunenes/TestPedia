# TestPedia

Quiz maker for middle and high schools. Build a multiple-choice test, get a code for it, and open the test with that code.

![A test](docs/test.png)

## Features

- Create a test with a title and any number of four-option questions
- Every test gets a 9-digit code
- Open a test by entering its code
- Browse all stored questions on the main page

![Test editor](docs/make.png)

## Run it

You need Windows and Visual Studio with the **.NET desktop development** workload (.NET Framework 4.7.2).

1. Clone the repo and open `Testpedia.sln`.
2. Let Visual Studio restore the NuGet packages, then press <kbd>F5</kbd>.

The included database has a sample test. Open it with the code `688485840`.

## Known limitations

- Answers are not scored yet, so **End Quiz** does nothing.
- Tests are stored in a local SQLite file, so a code only works on the computer where the test was made.

## Built with

C#, WinForms, .NET Framework 4.7.2, SQLite
