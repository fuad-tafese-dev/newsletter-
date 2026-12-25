# Newsletter Signup

This is a small Node and Express app for a newsletter signup page. A visitor enters their first name, last name, and email, and the server sends those details to the Mailchimp API to add them to my mailing list. There are success and failure pages depending on how the API responds.

I built it while learning Express, handling form data, and making HTTPS requests to an outside API from my own server. It is very similar to my other newsletter signup repo — I was practicing the same project more than once.

## How to run it

```
npm install
node app.js
```

Then open http://localhost:3000. You need your own Mailchimp API key and list ID. Important: keep the API key in an environment variable, not written directly in the code, and never commit a real key to GitHub.

Fuad Tafese — github.com/fuad-tafese-dev
