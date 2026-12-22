---
description: Sign in to JustAd and choose the advertiser to work with
---

Get the user signed in to JustAd, following the justad-connect skill.

1. Check whether `justad_list_advertisers` is in your tool list.
2. If it isn't, JustAd isn't signed in yet. If you have a tool that starts sign-in for the justad server, call it and share the link. Otherwise tell the user how to sign in:
   - Claude Code: run the `/mcp` command, select **justad**, then choose **Authenticate**.
   - Claude on the web or Claude Desktop: find **JustAd** in the **Connectors** list (in the chat's tools menu or the account menu) and click **Connect**.
   Explain the sign-in steps (JustAd phone number or email and password, the 6-digit code, then choose an advertiser). Ask them to tell you when they're done. Users without an account can sign up on the JustAd website.
3. Once the tool is available, call `justad_list_advertisers`, say which advertiser and agency are selected, and list the others they can switch to.
4. Briefly suggest what to do next, for example a weekly report, an account audit or a keyword plan.
