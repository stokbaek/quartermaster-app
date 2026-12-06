# Troubleshooting

## Movies show no information

The TMDB key is missing or wrong. Set it in **Settings → Metadata sources**. The
health warning on the System page goes away when it works.

## A download does not import

- The download client sees the file at another path: add a path mapping in
  **Settings → Download clients**.
- The file is not in the quality profile, or the import is blocked: **Activity** shows
  why, and **Manual import** lets you choose.

## A site says "Cloudflare" or gives no results

The built-in browser must run (the Helm chart starts it). **Settings → System → Logs**
shows its errors. Some sites change their check often; then try again later.

## The phone gets no notifications

Allow notifications for Quartermaster in the Android settings, and let it run in the
background. See [The phone app](phone-app.md).

## Something else

Look at the [issues](https://github.com/stokbaek/quartermaster-app/issues): maybe it is known. If not, open a new issue there
(you need a GitHub account), or use **Settings → Feedback** in the app.
