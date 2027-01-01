# Password Breach Pattern Explorer

An interactive look at how people choose passwords, based on the 2009 RockYou
breach: 32.6 million accounts and 14.3 million unique passwords. It includes a
web dashboard with a live password checker and a six-page Tableau workbook.

**[Open the live dashboard](https://sreevarun2006-ui.github.io/password-breach-explorer/)**

![Dashboard overview](docs/overview.png)

## Key findings

- **Half are too short:** 49.6% of accounts use fewer than 8 characters.
- **A few passwords are everywhere:** the 1,000 most common passwords cover 11.3% of accounts.
- **Nearly half are easy to guess:** about 49.5% of accounts score 0 or 1 out of 4 on the zxcvbn strength scale, estimated from a sample weighted by reuse.
- **Length matters most:** the average score rises from 1.0 at 6 characters to 3.7 at 16.
- **Common tricks barely help:** passwords with swaps such as `a` to `@` score 1.97 on average, and those with a plain dictionary word score 2.00.

## Password checker

The checker compares a password's length and pattern with the breach data and
scores it with zxcvbn. This runs in your browser, and the page's code does not
send or save what you type. Even so, please don't enter a real password.

![Password checker using the demo password monkey123](docs/checker.png)

## Open it

- **Web dashboard:** [open it online](https://sreevarun2006-ui.github.io/password-breach-explorer/), or download `index.html`. It needs an internet connection to load Chart.js and zxcvbn.
- **Tableau workbook:** open `tableau/Password_Breach_Pattern_Explorer.twbx` in Tableau Desktop or Tableau Public.

## Method

1. Each password was labelled by length, character types and structure, then grouped into 505 combinations with account counts.
2. A random sample of unique passwords was scored with zxcvbn (9,999 scored).
3. Sample scores were weighted by reuse to estimate strength across accounts.

**Built with:** Python, pandas, zxcvbn, Tableau, Chart.js, HTML, CSS and JavaScript. The Python scripts are not included in this repository.

## Data and privacy

- The source is `rockyou-withcount.txt` from [SecLists](https://github.com/danielmiessler/SecLists). The raw password list is not included here.
- There are no usernames or email addresses. Top passwords appear only by rank and count.
- The Tableau sample lists dictionary words found inside passwords. In 124 of 9,999 rows, the word is as long as the password, so it may be the whole password. None are linked to an account.

## Limitations

- The data is from 2009, so current habits may differ.
- Account-level strength is an estimate from a sample, not a full count.
- The findings describe patterns in one breach. They do not predict whether a given password will be cracked.

## Team

Sree Varun M, KVS Vishal and Parthiv Mudireddy. Final project for the Data
Visualization course at Amrita Vishwa Vidyapeetham, Bengaluru, November 2026.

## License

Our code, dashboards and written analysis are released under the
[MIT License](LICENSE). The licence does not cover the original RockYou
password list, which is not included here.
