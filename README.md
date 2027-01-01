# teddistory-comments

The comments of [blog.teddy-kim.com](https://blog.teddy-kim.com). They are kept in this repository's [Discussions](https://github.com/hello-mansoo/teddistory-comments/discussions), and [giscus](https://giscus.app) shows them at the end of each post.

**To leave a comment, go to the post on the blog** and sign in with GitHub there. Please do not open discussions or issues here: one that is opened by hand belongs to no post, and the blog does not show it.

## How it relates to the blog

| | Repository | What it holds |
|---|---|---|
| The blog | `teddistory-blog` (private) | The posts and the code of the site. At the end of a post it loads the giscus widget |
| The comments | `teddistory-comments` (this one, public) | One discussion for each post with comments, and the settings of giscus. No code |

```mermaid
flowchart TB
  subgraph blog["teddistory-blog"]
    post["A post<br/>/posts/infcon-2023"]
  end
  widget["giscus.app<br/>comment widget"]
  subgraph here["teddistory-comments"]
    settings["giscus.json<br/>which sites may show the comments"]
    thread["Discussion<br/>infcon-2023"]
  end
  post -- "loads, with the post's name" --> widget
  widget -- "checks the site" --> settings
  widget <-- "reads and writes" --> thread
```

They are apart for two reasons. giscus needs a public repository, and the source of the blog is private. And the giscus app needs access to the repository with the comments, which this way is not the one with the code.

## How a comment gets here

```mermaid
sequenceDiagram
  actor Reader
  participant Blog as Blog post
  participant giscus
  participant Here as This repository
  Reader->>Blog: opens a post
  Blog->>giscus: loads the widget with the post's name
  giscus->>Here: looks for the discussion of that post
  Here-->>giscus: its comments, or none yet
  giscus-->>Reader: shows them under the post
  Reader->>giscus: signs in with GitHub and writes
  opt first comment or reaction on the post
    giscus->>Here: opens the discussion
  end
  giscus->>Here: adds the comment in the reader's name
```

- **One discussion for each post.** It is found by the post's name in the address (`infcon-2023`), not by its title. A title can change without losing the comments, and the Korean and the English version of a post share them.
- **Only giscus and the maintainer open discussions.** They are in the *Announcements* category, where nobody else can start one.
- **The blog keeps no copy.** Comments do not pass through its server or its database. Whoever wrote one can edit or delete it on GitHub.

## Files

| File | What it does |
|---|---|
| [`giscus.json`](giscus.json) | The sites that may show these comments, and their order: oldest first. If the address of the blog changes, change it here too |
| `README.md` | This page |
