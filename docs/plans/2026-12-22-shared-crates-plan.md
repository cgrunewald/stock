# Shared crates: plan

Status: draft, 2026-12-22. Nothing is moved yet.

## Should we share code?

Yes, but only a little: about 800 lines today. The value is less in the lines
saved than in two new apps, Smudge and Sheaf, that would otherwise start with a
third and fourth copy of the same files.

## What the survey found

Same-named files compared line by line, ignoring blank lines and app names.
"Same" is the share of the smaller file found in the other.

| File | Splice and Spread | Verdict |
|---|---|---|
| `pointer.rs`: clicks for `ctl` | 100% | Share |
| `main.rs` | 81% | Leave: short start-up code that differs where it matters |
| `theme.rs` | 78% | Share the base colours; apps keep their own extras |
| `history.rs`: undo | 66% | Share: only the document type differs |
| `editor/input.rs` | 66% | Leave: tied to each editor |
| `session.rs` | 50% | Leave for now |
| `actions.rs`, `icons.rs`, `cli.rs` | 38–46% | Leave |
| `store.rs`: the project file | 33% | Leave: Splice stores media in chunks, Spread whole |
| `ctl.rs` | 31% | Share the socket half; commands stay in each app |

- **Spread only, wanted by the new apps:** `snapshot.rs` (a window capturing
  itself) and `gesture.rs` (trackpad).
- **Stet** grew separately. Its `ctl` and `session` share under 10% with
  Spread's. It could adopt the socket crate later, with no hurry.
- **Inside Stet**, the Substack and YouTube HTTP files are 87% the same. Fix
  that inside Stet's own workspace; no other app needs it.
- **mmux and crazyterm** build different things and share no candidate files
  with these apps by name. I did not compare them with each other. Two terminal
  apps may well overlap, but mmux's source is not openly licensed, so that is a
  separate decision.

## The crates

| Crate | Holds | Depends on gpui? |
|---|---|---|
| `stock-ctl` | Socket server and client, finding open windows, hang-ups, a command table that generates help and JSON schema | No |
| `stock-appkit` | Sent clicks, window capture, trackpad | No |
| `stock-pen` | Pen, finger and mouse samples with pressure and tilt, from AppKit and UIKit | No |
| `stock-history` | Undo and redo over any document type | No |
| `stock-ui` | Theme colours, buttons, icons, labels | Yes |

`stock-pen` is new code for Smudge, on Mac, iPad and iPhone. Sheaf can use it for
ink and signatures.

**Later, from Stet:** its iPhone and iPad support, meaning the iCloud folder,
pasteboard, app lifecycle and `bundle-ios.sh`. Smudge needs all of it. Move it
once Smudge's own version shows which parts are general.

**Later, once proven:** `stock-pixels`, the brush, blend and noise code. Spread's
paint code works on one flat picture and Smudge's will work on tiles. Build it in
Smudge first, then see what Spread can use. Sharing it now would freeze a guess.

### Why gpui decides the split

Splice, Spread and crazyterm use gpui 0.2.2. Stet uses 0.3.0 from a local
checkout. Cargo treats those as unrelated libraries, so a button made for one
does not fit in the other.

- `stock-appkit` avoids this. The code to be moved uses gpui only to reach the
  native window, and any window that implements `HasWindowHandle` can provide it.
- `stock-ui` cannot avoid it. Build it on 0.3.0, which is on crates.io, and start
  Smudge and Sheaf there. Splice and Spread can use it once they upgrade.

The upgrade also changes AppKit details: 0.3.0 handles pinching itself, so that
half of `gesture.rs` is needed only on 0.2.2.

## How this works with Cargo

One repo holds one workspace with many small crates. Apps depend on the crates
they need, by Git tag:

```toml
[dependencies]
stock-ctl    = { git = "https://github.com/cgrunewald/stock", tag = "v0.1.0" }
stock-appkit = { git = "https://github.com/cgrunewald/stock", tag = "v0.1.0" }
```

Cargo finds each crate by name anywhere in the repo, so there is no path to give.
`Cargo.lock` pins the exact commit. Nothing changes in an app until it moves to a
new tag, so work here cannot break an app by surprise.

### Editing an app and a shared crate together

Tagging for every experiment would be painful, so point Cargo at the local copy
while working. For one command:

```sh
cargo run --config 'patch."https://github.com/cgrunewald/stock".stock-ctl.path="../stock/crates/stock-ctl"'
```

For a longer session, put the same thing in the app's `.cargo/config.toml`, and
add that file to `.gitignore`:

```toml
[patch."https://github.com/cgrunewald/stock"]
stock-ctl    = { path = "../stock/crates/stock-ctl" }
stock-appkit = { path = "../stock/crates/stock-appkit" }
```

I tested this layout with a small two-crate repo on Cargo 1.100: a tagged
dependency, one shared crate using another, and both kinds of override.

**One trap, seen in that test:** an override rewrites `Cargo.lock` to drop the
pinned commit. Do not commit that change. If it slips through, `cargo build
--locked` fails, so CI should always use `--locked`. Removing the override and
building once restores the pin.

### Other rules

- The Git URL in every `[patch]` must match the one in `[dependencies]` exactly.
- All apps should use one tag for every stock crate. Mixing tags can bring in two
  copies of the same crate, whose types do not match.
- Keep SQLite out of these crates. Cargo allows only one version of the native
  library per program, and Stet and Spread are already on different ones.
- Never use plain `path = "../stock"` in a committed file. It breaks for anyone
  who has not cloned both repos side by side, CI included.

### Why not something else?

- **crates.io:** makes every change a public release, and these crates are only
  useful to these apps. Possible later.
- **One big repo for all apps:** the smoothest for Cargo, but it merges separate
  histories, releases and visibility. Too much upheaval for 800 lines.
- **Git submodules:** work, but add steps to every clone and pull.

## Visibility must be settled first

This repo is private. Splice and Stet are public, so if they depend on it, nobody
else can build them, and their GitHub Actions would need a token.

Make this repo public before either one adopts it. Some of the code comes from
Spread, which is private, so that is your decision. What would move is plumbing
and colours, not features. It also needs a licence; the apps use MIT.

Smudge, Sheaf and Spread are private and can use it as it is.

## Steps

1. **`stock-ctl`**, moved from Spread, with tests. Settings an app supplies:
   its name, file extension, and data folder. Add the streaming mode Smudge
   needs. Tag `v0.1.0`.
2. **Spread adopts it** and deletes its copy. This proves the crate on a real app
   before new ones rely on it.
3. **`stock-appkit` and `stock-history`**, the same way.
4. **Smudge and Sheaf start on these crates.** `stock-pen` is built here, with
   Smudge's second milestone.
5. **Splice adopts them**, once the repo is public.
6. **`stock-ui`** on gpui 0.3.0, shaped by what Smudge and Sheaf both need.

Rule for adding more: two apps use it today, and it has stopped changing. Until
then, copying is cheaper.
