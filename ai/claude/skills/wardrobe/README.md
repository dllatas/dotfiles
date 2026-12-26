# Wardrobe skill

- The wardrobe skill is storage-agnostic: `SKILL.md` describes how to maintain wardrobe records and does not assume a particular store, except for collection planning, which points to the Pallay CLI for commands.
- The current store is Pallay staging, reached through the `pallay` CLI: `PALLAY_SERVER_URL=https://pallay-staging.harokilabs.com pallay ...`. Sign in once with `pallay login`; the token is cached in `~/.pallay/oidc-token.json` and shared by every harness on the machine.
- Record shapes, statuses and fields come from the CLI itself (`pallay` with no arguments prints the commands); they are not restated here. The earlier store, the Habito Cabinet collection "Wardrobe", is no longer the source of truth.
- This README is a binding note only. `SKILL.md` is the source of behavior and is the file to edit.
