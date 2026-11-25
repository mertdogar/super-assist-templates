# update

Drafts updates from the app's commits: one for each change end users can see since the newest update, each a title and a Markdown body telling them what changed, and recording the last commit it covers. They are created as drafts. End users see nothing of them until a member publishes them in the dashboard, where they show in the panel's What's new.

## 1. Connect and read

Follow [connect.md](connect.md). In one `execute`, `GET /api/v1/projects/{id}/updates` and `GET /api/v1/projects/{id}/pages`, and return both. Each update in `data` has its `title`, its `state` and its `lastCommit`: the full hash of the newest commit it covers, or null on one a member wrote.

## 2. Find the commits

Run git from the app's repository. A draft counts as much as a published update, so commits a draft covers are never drafted again.

1. Keep the last commits `HEAD`'s history has, passing every non-null `lastCommit`:

   ```sh
   git rev-list HEAD | grep -Fx -e <lastCommit> -e <lastCommit>
   ```

2. When it prints any, the commits to read are those after them, oldest first:

   ```sh
   git log --reverse --no-merges --format='%H %ad %s' --date=short HEAD --not <each printed hash>
   ```

   In a straight history that is the newest update's last commit to `HEAD`. When it prints nothing, say there is nothing new since the newest update, and stop.

3. When it prints none, because the project has no update with a last commit yet or `HEAD`'s history has none of them, ask the user how far back to go: since a tag such as the last release (`<tag>..HEAD`), since a date (`--since=<date> HEAD`), or the last few commits (`HEAD~<n>..HEAD`). Name the newest updates' titles so they can tell what is already covered.

## 3. Sort the changes

Read each commit, `git show --stat <hash>`, and its diff where the message doesn't say enough. Group the commits into changes: one change may span several commits, and one commit may hold several.

Draft only what an end user of the app can see or would want to know: a new page, button, field, setting or option; a change to what one does, says or limits; a bug fix they would have met; something removed or moved; a speed-up they will notice. Leave out refactors, tests, CI and build changes, dependency bumps, developer docs, internal tooling, and work behind a flag that is off. A change an existing update already tells, by its title, gets no second one.

When no change is one end users can see, say so and stop. Nothing is drafted, so the next run reads these commits again.

## 4. Propose

Show each draft's title, a line of what it tells, and the commits it covers, by short hash and subject. Below them, list the commits left out in a line or two, so the user can bring one back. Let the user pick and change the drafts.

## 5. Write the body

- A `title` of up to 120 characters, plain text, saying what changed: "Export orders to CSV", not "CSV export v2".
- A `body` of Markdown: a sentence or two up to a few short paragraphs, written to end users. Say what changed, where to find it and what to press, naming pages, buttons and fields in the app's own words: the catalog's page names and the labels the code shows.
- The panel shows the title above the body in a narrow column, so the body needs no heading of its own.
- Never name commits, pull requests, files, functions or other internal names.

The body follows an article's rules, as [article.md](article.md#3-write-the-body) says, except that an update holds no video and no link to an article: no raw HTML, no `javascript:` or `data:` address, and no image but one uploaded to the update. The save stores the body in one normal form, and the answer's `body` is what is stored.

An image uploads to its update through curl with an organization key, as [article.md](article.md#5-images-and-videos) shows, to `POST /api/v1/projects/{id}/updates/{updateId}/images`; then `PATCH` the body with the answer's `src`. Without a key, leave images out and name in the hand-off where each goes.

## 6. Create

In one `execute`, oldest change first, `POST /api/v1/projects/{id}/updates` for each draft the user picked, with its `title`, `body` and `lastCommit`: the full hash, as `%H` prints it, of the newest commit the change covers. Each answers `201` with the update, its `state` `draft`; return what they answered.

A draft a member deletes takes its last commit with it, so the next run reads again the commits no other update covers.

## What is refused, and what to do

| Answer                | Why                                                                                            | Do                                                                                    |
| --------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `400 body_refused`    | Raw HTML, a `javascript:` or `data:` address, or an image from elsewhere, in `details.refused` | Write it in Markdown, as [article.md](article.md#what-is-refused-and-what-to-do) says |
| `400 invalid_request` | A title over 120 characters, a body over 100,000, or a `lastCommit` that isn't a full hash     | Shorten it, or send the hash as `git log --format=%H` prints it                       |
| `403 forbidden`       | Publishing, unpublishing or changing an update's date with an organization key                 | Leave it to a member; see [Done](#done)                                               |

## Done

Done when every update the user picked answered `201`. This command drafts only. Publishing an update, its date and unpublishing it are a member's job in the dashboard: the API refuses an organization key all of them, and on the MCP server, which acts as the member, leave them to the member too.

The hand-off names each draft with the commits it covers, and says a member publishes it on the project's **Updates** tab once the change is live for end users, since publishing shows it in What's new at once.
