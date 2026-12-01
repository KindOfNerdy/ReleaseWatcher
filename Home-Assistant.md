# Home Assistant

ReleaseWatcher reads what is installed in a **Home Assistant** instance – Core, integrations, cards and other
components whose update entity names a repository – shows it on the **Home Assistant** page and uses it as the
installed version of the repositories you watch.
**It is read-only unless you switch installing on for a connection.**

It works with any installation (Home Assistant OS, Container, Supervised, Core) because it only needs the address and
a token. A Home Assistant OS virtual machine on a Proxmox node is covered by [[Home Assistant OS]] as well.

## Add a connection

1. In Home Assistant: *Profile → Security → Long-lived access tokens → Create token*.
2. In ReleaseWatcher: **Settings → Connections → Home Assistant → Add connection** – the address
   (e.g. `http://homeassistant.local:8123`), the token and an optional name. **Test connection** reads Home Assistant
   without saving and shows how many update entities name a repository.

> Home Assistant tokens cannot be limited to reading – create the token for a **user without administrator rights**.

The token is stored encrypted, shown only masked and sent only to the address it was saved for: when you change the
address of a connection, enter the token again.

Connections are read on `HOME_ASSISTANT_CHECK_CRON` (default `0 */6 * * *`, **Settings → General → Check schedules**)
and with **Check now** on the page. Switch **Check on schedule** off in a connection to pause it.

## What is read

Per connection: `GET /api/config`, then `GET /api/states`. While Home Assistant is still starting (its state is not
`RUNNING`), nothing is stored and the components read before are kept – the integrations and their update entities are
not loaded yet then. Every `update.*` entity Home Assistant can install whose `release_url` names a repository becomes
a component with its installed version, the newest version Home Assistant knows of and whether Home Assistant reports
an update (its state is `on` – a newer pre-release or a skipped version is no update).

| Entity | Repository |
| --- | --- |
| `release_url` is a GitHub repository or one of its releases (`https://github.com/owner/name/releases/tag/v1.2.3`) | `owner/name` |
| `release_url` is a release on Gitea/Forgejo or GitLab (`https://codeberg.org/owner/name/releases/tag/v1.2.3`) | `host/owner/name` |
| Home Assistant Core | `home-assistant/core` |
| Add-on (no `release_url`) | its project URL from the Supervisor, when that is a repository of its own; if it only names a website, the repository of its add-on store – unless the store points to another project too |

Add-ons are read through the Supervisor (`supervisor/api` over the WebSocket API, admin-only): their update entity has
the unique id `<slug>_version_latest`. Without a Supervisor (Container and Core installations) or without
administrator rights the other components are read as before. An add-on that names no repository of its own is kept
with **no repository** and can be linked by hand (see below).

Left out:

- entities without a link – mostly device firmware,
- entities Home Assistant only announces and cannot install – integrations that report the version of a server running
  elsewhere (Immich, ntfy, Uptime Kuma …); watch that server's repository with its own installed version instead,
- links to a file in a repository – blueprints and folders in a collection repository (their version is not a
  release of that repository; such an add-on shows **no repository**),
- release notes pages and gists.

## Repository link

A component belongs to the repository its update entity names – usually there is nothing to set:

- When that repository is **watched**, the component is linked to it. It shows *Update available* for newer releases
  of the repository, and its installed version counts for the repository's [[Vulnerabilities]].
- When it is not watched yet, **Watch** adds it to the watch list. Nothing is added on its own – use the filter
  **Not watched** to go through the suggestions.
- **Linking by hand:** choose any component under *Installed version from* in a watched repository's settings – e.g. an
  add-on with **no repository**, or one whose entity names the wrong project (Music Assistant: `music-assistant/server`).
  The choice is kept for that entity across checks; choosing the component in the repository it names itself drops it
  again.

### Installed version of the repository

A watched repository reads its **installed version** from the component: after every check, and when you add the
repository, the version Home Assistant reports is taken over – unless the repository already has a version URL or
reads its version from an app on a machine or a Docker container. In the repository's settings the component is
listed under *Installed version from*, where you can stop or choose it again.

- A commit hash is never taken over (it cannot be compared with releases).
- When the component disappears, its connection is removed or the entity names another repository, the repository
  keeps the last version as entered by hand and says why.

## What you see per component

- **Installed version** and, when there is a newer one, the version an update would bring: the latest release of the
  watched repository, otherwise the version Home Assistant knows of.
- **Update available** – for a repository that is not watched it opens the release Home Assistant links to;
  **Up to date** otherwise.
- **Commit** – the installed version is a commit hash (a repository without releases). It is shown, but cannot be
  compared with releases.

Filters: **Updates**, **Not watched**, and a search over component and repository names. The sidebar shows the number
of components with an update. When a connection cannot be read, its error is shown and the components read before are
kept.

## Installing updates

By default updates are **only read**. With **Install updates from ReleaseWatcher** switched on in a connection, an
**Install** button appears next to every update Home Assistant offers:

- It installs exactly the version Home Assistant offers (`update.install`) – ReleaseWatcher never picks one.
- **Backup first** is offered where the entity supports it (e.g. Core and add-ons).
- One update at a time per connection. Home Assistant Core restarts while it updates; ReleaseWatcher waits until it
  answers again.
- Custom integrations still need a **restart of Home Assistant** afterwards. ReleaseWatcher does not restart it by
  itself; the **Restart** button of the connection does it when you ask for it and waits until Home Assistant answers
  again.
- Only what Home Assistant reports as an update can be installed – never a downgrade, e.g. from a newer pre-release.
- **Check in Home Assistant** – a watched repository can have a newer release than Home Assistant has reported yet (it
  checks on its own schedule). The button asks it to look now: marketplace and HACS entries are refreshed there (like
  *Update information*), any other entity through `homeassistant.update_entity`. Then the connection is read again, and
  the update can be installed. **Check now** and the scheduled check do the same first for every component whose
  watched repository is ahead (at most 10 per check). Refreshing marketplace entries is admin-only, so both work with
  installing switched on only.
- When an installation fails, the reason stays next to the component until the next one works.
- **Update** in the page header installs several at once: it ticks every update that can be installed, you untick what
  you don't want and choose **Backup first**. They are installed one after another per connection, Home Assistant
  Core last (it restarts); the **operating system** is left out because it restarts the machine – install it on its
  own. The run stops when Home Assistant refuses for lack of administrator rights, and the connection shows what is
  being installed and how many follow.
- **Restart needed** – after installing an integration or card that loads only at startup, the marketplace (and HACS)
  file a repair issue `restart_required`. Every check reads the repair issues (ignored ones don't count), and the
  connection shows *Restart needed* with their names; after **Update** the restart is offered once.

> Home Assistant lets only administrators install updates and restart it. Reading works with any user, but for
> installing and restarting the token must belong to a user **with** administrator rights.

## Backup

Connections are not part of an exported [[Configuration]] backup – a connection is of no use without its token. The
export lists them under the secrets it left out; add them again after an import.

## API

`GET /api/home-assistant` and `/api/home-assistant/connections…` – see [[REST API]].
