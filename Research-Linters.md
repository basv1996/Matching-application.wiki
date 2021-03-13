![JSLint vs JSHint vs ESLint](https://github.com/basv1996/Matching-application/blob/main/public/img/imgWiki/Linters_VS.png)
## What are linters?
A `linter` is a tool that can analyze your code and it will show you errors, bugs, styling errors and other "suspicious" constructs. So a linter can help you debug your code. A linter will give back a report with the line numbers and tell you how to fix the "problem".

## Why use linters?
Linting code is already part of JavaScript projects. But there are a lot of benefits a linter has to offer like:
* Code readability 
* Pre-code review
* Finding errors before execution
* Pre-established rules when working in a team

Especially when you are working in a team project it's a great tool to establish rules for the project. When during the process a new member is ontroduced to the team it will help the newcomer avoid some undesired writing styles into the project

## Populair linters
There are multiple linters for multiple coding languages. There are 3 linters for JavaScript that have been the most populair under the development community. These linters are:
1. JSLint
2. JSHint
3. ESLint

These 3 linters all have an online GUI. These three linters offer plugins (extensions) for different text editors like Atom, Sublime and VSC. These extensions will lint the code in the text editor.

### JSLint
JSLint is one of the oldest linters and is created in 2002. This linter does not allow much tweaking and configuration for it. JSLint is also very stubborn when linting, you can't add custom rules, there are undocumented features and difficult to know which rule is causing an error.

### JSHint
JSHint comes with a lot of sensible defaults but allows way more configuration. It is easy to use in bigger projects. The linter comes with a good documentation for all the rules so you'll know what they'll do. The disadvantage of this linter is that is comes with a very relaxed and simple default configuration. It's more difficult to get to know which rules you need to modify to fix the error.

### ESLint
ESLint is most recent linter in this list. This linter is great when you want to be in control of it all, it is extremely configurable. It will give you a concise output but this will include the rule name by default. So you'll know which rules in the code are causing the error messages. The rules list in the documentation. So ESLint is very flexible, very extensible, easy to understand the output and has the best ES6 support. The only problem with ESLint that it requires some configuration and it is a bit slow but that isn't an obstacle to worry about.

## What does the marketplace tells us?
The marketplace for VSC can tell us some additional information about the linters that won't show up in articles. So a good thing to look at it is when the linter extension was last updated. This will tell me if the extension is properly maintained. An other factor to look at is it's popularity. If a linter is downloaded a significant amount of times more than the other then this will mean it's more popular in the development community.
| JSLint | JSHint | ESLint | 
| ------------- |:-------------: | :-----: | 
| Last update: 30-07-2016 | Last update: 10-11-2020 | Last update: 11-03-2021 | 
| Downloads: 137,000  | Downloads: 1.8 Million | Downloads: 13.4 Million | 
| Stars: 3.5 (4 reviews) | Stars: 4 (30 reviews) | Stars: 4.5 (161 reviews) |

So according to this table it looks like that ESLint is the most popular and it is maintained better than the other linters. 

## Which one to chose?
> "I chose you ESLint"

ESLint is a great choice to use as a linter when wanting to check coding styles and checking the code for bugs and errors. 

## Sources
* Guimarães, G. (2020, 4 december). What is a linter and why your team should use it? Geraadpleegd op 11 maart 2021, van https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it
* JavaScript Linters. (z.d.). Geraadpleegd op 11 maart 2021, van https://gomakethings.com/javascript-linters/
* Hartikainen, J. (2015, 15 maart). A Comparison of JavaScript Linting Tools - SitePoint. Geraadpleegd op 11 maart 2021, van https://www.sitepoint.com/comparison-javascript-linting-tools/
