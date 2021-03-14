Here are some common issues and how to fix them


### I can't connect to AirTable

Make sure your `.env` file looks like this (with your DB ID and API key replacing the samples) and does not contain `[` `]` around the variable.

```
AIRTABLE_DB_ID=sAmPlEdBiD
AIRTABLE_API_KEY=sAmPlEaPiKeY
```

Note that these values are secrets, so do not share them publicly.


### I use Windows and am getting strange diffs

Make sure you follow Unix-style linebreaks:

https://qvault.io/2020/06/18/how-to-get-consistent-line-breaks-in-vs-code-lf-vs-crlf/