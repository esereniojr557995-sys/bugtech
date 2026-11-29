BUGTECH WEBSITE - HOW TO PUT IT ON VERCEL

1. Open index.html in VS Code. Near the bottom, find the block that says
   "EDIT THESE LINKS BEFORE DEPLOYING" and replace the three links with your
   real Facebook page, Messenger (m.me/yourpage) and email.

2. Easiest way (no coding):
   - Create a free account at vercel.com.
   - Install Node.js, then in a terminal inside this folder run:
         npx vercel
     Answer the questions (accept the defaults). When it finishes it prints
     your website link, for example https://bugtech.vercel.app
   - For the final link run:  npx vercel --prod

3. Or use GitHub: upload this folder to a new GitHub repository, then in Vercel
   choose "Add New > Project", import the repository and press Deploy.

4. Send the final link back and the QR code and the highlighted spots in the
   flyer and the business plan can be filled in.

Files: index.html (the site), logo.png, vercel.json
