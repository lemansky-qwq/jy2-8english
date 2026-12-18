Learning English - static student forum

Files:
- index.html: Home page with four English posts
- about.html: Separate About page
- login.html: Static login demo
- register.html: Administrator-approval membership page

Deploy:
Upload all four HTML files to the root of a GitHub repository.
For Cloudflare Pages, connect the repository, choose Framework preset: None,
leave Build command empty, and set Build output directory to /.

Custom avatars:
The current avatars are letter placeholders. Later, create an images/ folder,
put each member's image in it, and replace the letter inside each .avatar with:
<img src="images/member-a.jpg" alt="Student A">
Do the same for the mini-avatar elements in the group sidebar.

Important:
This is a static front-end demo. Login, account creation, and request submission
are visual interactions only; no credentials or form data are stored or sent.
