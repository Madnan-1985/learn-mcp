# Step 00: Readiness Check â€” Notes

Date: 2026-12-26

## Tool versions

| Tool | Version |
| --- | --- |
| Node.js (`node --version`) | v24.22.3 |
| npm (`npm --version`) | 11.9.0 |
| Git (`git --version`) | git version 2.56.0.windows.1 |
| Cloudflare CLI (`npx cf --version`) | 1.4.0 |

## The seven checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | Not yet | Fork, clone, sync and pull done; diff, commit, tag and push still to do myself. |
| 2. The terminal | Yes | Env var test done; dev stayed in that window only and did not come in a new window. |
| 3. Reading TypeScript | Yes | Answered all three questions today after reading the function. |
| 4. HTTP, JSON and APIs | Yes | curl test done: 200, application/json, main, 404 if missing. |
| 5. SQL basics | Yes | Passed earlier. |
| 6. Keeping secrets safe | Yes | Answered today. |
| 7. Working with Claude in a Claude project | Not yet | I did the setup check and all five skills are available. The work-checker self-test passed 35 out of 38. The practice-questions self-test crashed on Windows with a file not found error. I did not edit the skill code because we are not allowed to edit it. |

## Reflection

- What I learned: how a GitHub repo is connected, synced and forked, how MCP servers are tested, how skills are seen, what a 404 error is, and SQL basics. I also saw where secret codes are kept, and read about the Neon database, Cloudflare and the curl test. I am learning how to commit my code and the things I make through GitHub in this bootcamp, and how to check the required tools and their versions.
- What was hard, and how I got past it: starting was very difficult, but as I started doing the project, things and steps started making sense. A little more detailed instructions would make things easier to understand. The coding part felt a little difficult because coding is not in my practice right now.
- What I will learn next on my own: I will work further on these things so my knowledge becomes a little more in depth.

## My understanding

- The secret code is kept in the .dev.vars file locally. In production it goes to Cloudflare's secret store. Only the code is deployed and runs, and when the code runs it secretly takes the key from Cloudflare. If the original key accidentally becomes public, rotate it: change and delete the key immediately so it cannot be used again, and update and replace it with another key.
- In Claude, I first checked the setup: the versions of Node.js, npm, Git and the Cloudflare CLI, and the bootcamp skills build-mcp-server, build-mcp-app and build-mcpb. The tools and skills were available.
- A server that Claude and ChatGPT reach over the internet is a remote MCP server over streamable HTTP transport.

- Reading the checkStock function: quantity 2.5 is rejected because int means a whole number with no decimal part. await waits for fetch to bring the data from the server through the API URL. A 404 means the service answered but the requested thing was not found; it does not mean there is no response.
- My local folder is linked to my GitHub fork from the first clone, but it does not sync by itself. Sync fork updates my GitHub fork from the original repo, and pull brings it into my local folder.
- Neon is the database, Cloudflare runs the deployed code, and GitHub stores the code. GitHub alone does not run the app.

