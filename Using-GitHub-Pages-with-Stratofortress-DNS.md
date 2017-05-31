Surprisingly, GitHub Pages works out of the box with Stratofortress.

Before continuing, make sure that you're using our nameservers -

Windows how-to: https://github.com/StratofortressDNS/guide/wiki/Changing-to-Stratofortress-nameservers---Windows

macOS how-to: https://github.com/StratofortressDNS/guide/wiki/Changing-to-Stratofortress-nameservers---macOS

Linux how-to: https://github.com/StratofortressDNS/guide/wiki/Changing-to-Stratofortress-nameservers---Linux

Android how-to: https://github.com/StratofortressDNS/guide/wiki/Changing-to-Stratofortress-nameservers---Android

iOS how-to: https://github.com/StratofortressDNS/guide/wiki/Changing-to-Stratofortress-nameservers---iOS

***
1. Create a new GitHub repo. Whether it's private or public doesn't matter.

2. Register your domain here: https://docs.google.com/forms/d/1seScb4s3kKppF74HFk0Qr_wJvP5gfhb8nNT8HLTWolc/edit

3. Use Jekyll or static HTML to build your website.

4. In the GitHub repo's settings, choose the branch to be hosted (in most cases, this is `master`), and click **Save**.

5. Create a file called `CNAME` at the root of your repository, and put the domain you chose in step 2. For example, if I registered `cool.stuff`, this would be the contents of my `CNAME`:

```
cool.stuff
```

6. Check your domain!

*Please note: GitHub my display a warning or email you about an invalid domain. Ignore these.*