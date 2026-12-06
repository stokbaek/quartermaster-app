<!-- Generated from the Quartermaster guide; changes here are overwritten. -->
# Move in from the old apps

**Settings → Import from other apps** reads the old apps through their API. Your files
stay where they are: a movie keeps its folder and its file.

## The order

1. **Prowlarr**: the indexers.
2. **Radarr**: movies, files, quality profiles, library folders, download clients.
3. **Sonarr**: series, episodes and their files.
4. **Bindery**: authors, books and their files.
5. **Seerr** (Overseerr or Jellyseerr): the requests and their users. Do this last,
   so that an approved request finds its movie or series.

## How to import

1. Choose the app, and type its address as the Quartermaster server reaches it, for
   example `http://radarr:7878`.
2. Paste its API key. Radarr, Sonarr and Prowlarr show it in Settings → General; Seerr
   in Settings → General → API Key.
3. Click **Check** first. The check changes nothing and tells what the import will do.
4. Click **Import**.

An import can run again: it does not make doubles.

## Seerr

- A user is found by the Plex account, then the email, then the name.
- A Plex user without an account gets one with the role requester, and signs in with
  Plex.
- A local Seerr user without an account is in the report: add the user in
  **Settings → Users**, then import again.
- An approved request that the library does not have becomes "failed": approve it
  again in **Requests**, and Quartermaster adds and searches it.
