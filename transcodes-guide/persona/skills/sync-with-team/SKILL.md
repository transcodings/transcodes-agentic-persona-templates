---
name: sync-with-team
description: Version Personas, share Knowledge Bases, migrate a Local library, and use Organization — use when asked about sync, versions, upload, pull, tags, backups, invites, or moving local work into an organization.
---

# Prerequisites
- Signed in. Sync to Cloud and invites need Standard. Sync Latest, Version History, and delete work on Free when a cloud copy already exists.
- Persona vs Knowledge Base.
- Exact name, and whether they are uploading this device or getting the team copy.

# Steps
1. Open Transcodes Desktop → Organization. Tabs: Members, Personas, Knowledge Bases, Migration, Organization (plan and org name).
2. Personas tab and Knowledge Bases tab each have two tables:
   - Needs attention — local only, organization only, local changes, update available, conflict.
   - Up to date — already In Sync.
3. Read the status before clicking:
   - Local Only — this device only. **Sync to Cloud** (Standard). Type a tag the team will recognize (not a version number).
   - Organization Only — on the team, not here. **Sync Latest**.
   - Local Changes — edited here. Sync to Cloud to share, or Undo Changes to replace this device with the organization copy. The bytes from just before that stay as a new file with backup in the name. The organization version does not change.
   - Update Available — team is newer. Sync Latest.
   - Conflict — both sides changed. Sync Latest keeps this device's differing bytes as a backup-named file, then puts the organization copy on the original path.
   - In Sync — this device matches the organization copy. Sync to Cloud stays off. Sync Latest stays available and receives 0 files when nothing differs.
4. Persona upload creates the next revision (v1, v2, …) plus the tag. Version History can make an older revision the next latest number and drop that older number. Files on this device stay until Sync Latest. A linked Knowledge Base must already be in the cloud.
5. Knowledge Base upload does not create a revision list. It replaces the one shared latest copy and updates the tag. Do not promise an old Knowledge version they can restore from the team.
6. A file with backup in the name is an ordinary file in the same list, not a separate status. Sync Latest does not group those files at the bottom. Uploading one follows the same plan rule as any other file. Undo Changes does not restore an older backup file.
7. Members tab: Invite. An accepted member is a billed seat on Standard. Owners can transfer ownership, suspend, or remove.
8. After Sync Latest, Apply the Persona to each project folder that should see the new copy. Sync is not Apply. Uploading does not update Claude or Cursor until someone Applies (or auto-apply runs on a remembered folder on this device).
9. If a Persona push fails because a linked Knowledge Base is unpublished, upload that Knowledge Base first, or unlink it.
10. Moving the old Local library into the signed-in organization is Migration, not Sync to Cloud. It copies. It does not delete the Local originals, and it does not publish to the team.
    - First time this organization workspace is opened and Local data exists: **Migrate From Local Device**, or **Start from Scratch**. Copy Selected. Linked Knowledge Bases are selected with their Persona.
    - Later: Organization → Migration → Copy Selected. An item already in this organization workspace shows Included and cannot be copied again.
    - After the copy, the organization workspace on this device has the files. The team gets them only when someone uses Sync to Cloud on Standard.

# Gotchas
- Signed-out Organization tabs cannot list remotes.
- Knowledge Bases have no “go back to v3” on the team. Personas do, through Version History, and that becomes the next latest number.
- Deleting the organization Knowledge Base copy is not available in the plugin. Use Desktop. Delete does not require Standard.
- A backup-named file does not Apply by itself. Other machines Sync Latest, then Apply.
- How To Use → Versioning shows the two directions: Sync to Cloud makes this device the team's next latest copy. Sync Latest replaces this device, and a different local file stays as backup.

# Output
**Deliverable** — Which item, which table, upload or download, tag or revision, backup if any, and whether a project Apply is still required.
**Done when** — The Organization table shows the intended state and they know which folders still need Apply.
