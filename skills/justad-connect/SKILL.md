---
name: justad-connect
description: JustAd requires the user to sign in before any of its tools work. Use this skill whenever the user asks about their ads, campaigns, spend, leads, reports, WhatsApp alerts or marketing, or mentions JustAd, and the justad tools (such as justad_list_advertisers) are not in your tool list, or a JustAd tool says authentication is required. It tells you how to get the user signed in before doing anything else.
---

# Sign in to JustAd

Every JustAd tool requires the user to sign in to their JustAd account. Until they do, the client hides the justad server's tools, so you won't see `justad_list_advertisers` or any of the platform tools. That doesn't mean JustAd is unavailable. It means the user hasn't signed in yet.

## Check first

Before working on any JustAd request, check whether `justad_list_advertisers` is in your tool list. If it is, you're connected: continue with the justad skill. If it isn't, or a JustAd tool returns "Authentication required" or 401, get the user signed in.

## Get the user signed in

1. If you have a tool that starts sign-in for the justad server (for example one named like `mcp__justad__authenticate`), call it and give the user the sign-in link it returns.
2. Otherwise, tell the user JustAd needs them to sign in, and how:
   - **Claude Code:** run the `/mcp` command, select **justad**, then choose **Authenticate**.
   - **Claude on the web or Claude Desktop:** find **JustAd** in the **Connectors** list (in the chat's tools menu or the account menu) and click **Connect**.
3. Explain what they'll see in the browser window:
   1. Sign in with the phone number or email of their JustAd account and their password.
   2. Enter the 6-digit code sent by WhatsApp, SMS, email or their authenticator app.
   3. If asked, choose the advertiser to work with. They can switch later from the chat.
4. Ask them to tell you when they're done, and stop until they confirm. You can't complete the sign-in for them.
5. Once the tools appear, call `justad_list_advertisers`, say which advertiser and agency are selected, and continue with the original request.

Users without an account can sign up on the JustAd website.

## While the user isn't signed in

- Don't answer as if you had their data, and never make up numbers.
- Don't tell the user JustAd isn't available. It's part of this plugin and only needs sign-in.
- You can answer general marketing or strategy questions, but say that signing in lets you use their real accounts, campaigns and keyword data.
