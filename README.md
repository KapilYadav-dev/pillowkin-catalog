# pillowkin-catalog

Pillowkin's public, read-only catalog and redistributable remote media. This is intentionally separate from the private Android application source and built-in asset library.

Current snapshot: **revision 14 · Fuji Blossom Garden, Manhattan street, Santa's snowy cabin and Moonlit Graveyard**. Moonlit Graveyard uses original Gothic garden terrain and a separate moving ghost (143,524 new media bytes), referencing existing free wind, crickets, owl and rain layers. Santa's snowy cabin uses an original alpine terrain and separate Santa sprite (229,730 new media bytes), animated using renderer 2 and existing free `snow`, `winter`, and `fire` sound IDs. Fuji retains both independently selectable CC0 Japanese field recordings and its original remote terrain (3,838,583 bytes). Manhattan uses original animated terrain/vehicle/signal artwork (237,878 media bytes), built-in free traffic/crowd sound IDs, and an independently downloadable real CC0 Brooklyn horn (152,911 bytes). No built-in recordings are republished here. Revision 14 requires renderer 2; clients below that renderer retain their last compatible cached snapshot. All previous immutable revision files remain available. See [recording credits and provenance](public/CREDITS.txt). CC0 recordings remain available under their source terms; we do not claim exclusive copyright in them.

## Hosting

Deploy **only `public/`** as the static output directory, on an owner-controlled HTTPS host. No build command, functions, database, API keys, accounts, or authenticated server endpoint are required for this free-content catalog. The Android app is configured with only the deployed `catalog.json` URL; asset and manifest URLs resolve relative to that index on the same origin. Do not point Android at the GitHub HTML viewer or use an unverified host URL.

The mutable index uses 60-second revalidation with ETag. Versioned manifests and SHA-256-named media are immutable and can cache for one year. The provided `_headers` configures those headers for compatible static hosts. No data or payment endpoint belongs here.

## Structure

```
public/
  catalog.json                     # one configured entry point (schema 2)
  revisions/<revision>/sounds.json # independent sound registry
  revisions/<revision>/worlds.json # world layouts, effects, references to sound IDs
  media/<SHA-256>.<ext>            # validated OGG/M4A/WebP objects
  CREDITS.txt                      # source / author / license and transformation records
  _headers
```

Every revision is a complete snapshot of remote content, not a delta. A sound does not require a world. Worlds reference stable sound IDs (remote or eligible built-ins). New media must be accompanied by its exact hash, byte count, and extension. Existing IDs retain their original UTC `createdAt`. Each new complete revision increments the revision integer, uses a new UTC `createdAt`, and supplies both parts with the identical revision metadata.

## Publish a new world or sound

1. Begin from the current full manifests, including existing entries and masks. Use the **Pillowkin World Studio** and `.agents/skills/pillowkin-world-authoring/` skill in the private application checkout; author new art and/or sound entries on a private staging copy.
2. Obtain and document actual commercial **redistribution** rights before adding any media. Prefer original material with documented rights or genuine CC0/public-domain field recordings. For commercial licenses or attributed works verify that your license permits selectable, loopable, offline-downloadable use in an app, and that any required attribution is visible. A hash is an integrity check, not evidence of copyright ownership. Do not upload private, third-party disputed, paid, or unlicensed creator assets.
3. Encode media in supported formats: transparent WebP for terrain/props, Ogg Vorbis/Opus or M4A AAC for loops. Stage using `remote-catalog/stage_asset.py` in the private app repo, or compute SHA-256 and exact byte counts. Use only the hashed filenames in `public/media/`; retain earlier content-addressed objects and immutable revision paths for in-flight clients, subject to legitimate takedown obligations.
4. Create new versioned `sounds.json` and `worlds.json` with the complete registry. Update both index pointers/metadata together. Validate the candidate and the previous full snapshot using the private repo's preflight script:

```sh
python3 /path/to/Pillowkin/.agents/skills/pillowkin-world-authoring/scripts/validate_pack.py \
    --repo /path/to/Pillowkin \
    --catalog /path/to/staging/public/catalog.json \
    --media /path/to/staging/public/media \
    --previous /path/to/previous/public/catalog.json
```

The validator rejects unknown or dangling sound references, invalid coordinates, hashes, sizes, timestamps, invalid tier/asset combinations, and malformed availability masks. Test media decoding and the actual native experience with an endpoint-enabled QA build before publication. Record source author, exact acquired and encoded SHA-256, source/license URLs, modifications and relevant approvals in the credits/private rights register. For CC BY or other attribution-based licensing, also ensure the app presents the required attribution.

5. Commit all new immutable media/manifest files and the validated index update together. A static deployment must have the required objects available before exposing its new mutable index. Verify the deployed index, both manifests, every newly referenced object, expected HTTP headers, checksum integrity, and device refresh. Never change content at an already-published immutable revision or SHA filename. Roll forward to a higher revision to correct or restore content.

## Hide, restore or retire content

`disabledSoundIds` and `disabledWorldIds` are optional full arrays on the index. They may contain the exact IDs of known built-in or authored remote entries. Retain any existing unrelated masks. Empty or omitted means no disabled IDs in that category. Do not add unknown, retired, duplicate, or wrong-kind IDs.

- Hiding a sound removes it from available playback/mixes; linked world effects/layers are filtered. If every positive layer is unavailable, the world is unavailable too.
- Hiding a world does not automatically hide its sounds.
- Restore an entry by removing its ID from the mask in a new, complete revision. Remote media may re-download if its unused cached copy was pruned. Built-in physical APK/PAD content cannot be deleted by JSON.
- Retire a remote entry only by intentionally omitting it from a newer complete manifest and repairing references and masks. This is different from temporarily masking it.

A malformed or failed refresh cannot activate a partial snapshot. Offline devices retain the last valid catalog until they sync. Manual conditional checks and foreground refresh apply updates; no continuous polling during sleep sessions.

## Security and limits

This repository is public by design, not a protected content service. Never commit private application source, signing keys, API tokens, private records, raw creator masters, paid-only media, user/purchase data or analytics. Use the private app repository for licensing evidence and authenticated paid delivery. Protect main, review rights/validation before publishing, and keep the one endpoint stable across revisions.
