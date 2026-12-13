# who-doesnt-follow-back

a way to check for the annoying idiots who follow 2 follow then unfollow u

A private Instagram follow-back checker. Drop in your Instagram data export and see who you follow that doesn't follow you back, plus fans you don't follow back.

Everything runs in your browser. Your files are never uploaded anywhere, and it never asks for your Instagram password.

## How to use it

1. Open `index.html` in a browser (or the GitHub Pages link, if it's turned on).
2. Get your export from Instagram:
   - Menu → **Accounts Center** → **Your information and permissions** → **Download your information**
   - **Some of your information** → tick only **Followers and following**
   - **Download to device**, date range **All time**, format **JSON**
3. Instagram emails you a .zip. Drop it on the page (or drop `followers_1.json` and `following.json` together).

You get:
- the count of accounts that don't follow you back
- a searchable list with links to each profile
- a "Your fans" tab for people who follow you that you don't follow
- a button to copy the list

## Why not just type a username?

Instagram doesn't let outside websites read follower lists without logging in. Sites that claim to do it from a username either ask for your password or break Instagram's rules. The official export is the safe way.

## Credits

Design built with [Hallmark](https://github.com/nutlope/hallmark) by Nutlope (Sticker theme). `tokens.css` and `base.css` come from Hallmark's scaffold (MIT).

## License

MIT
