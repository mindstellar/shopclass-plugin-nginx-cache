# Changelog

## 0.6.2

### Changed
- Tested with Shopclass 7.2.

## 0.6.1

### Changed
- The fallback for cores older than 7.0 is removed.

## 0.6.0

### Changed
- Needs Shopclass 7.0.0 or newer; uses `getInstance()` in place of the deprecated `newInstance()`.

## 0.5.4

### Fixed
- The cache bypass cookie list now includes `oc_theme` and `oc_admin_browsing`, and follows core's list.

## 0.5.3

### Changed
- Docs: README rewritten in plain language.

## 0.5.2

### Fixed
- Cron and CLI on the Docker image also leave purge-everything to Shopclass 6.4.3+.

## 0.5.1

### Fixed
- On the Docker image (core 6.4.2+, `OSC_MICROCACHE=1`) the plugin no longer sends its own purge-everything, which always failed and left a retry queued.

## 0.5.0

### New
- Purges the whole cache on core's `page_cache_purge` (theme, plugin and settings changes).
- **Purge everything now** button on the settings page.

### Changed
- Test purge also proves purge-everything.

## 0.4.1

### Changed

- Tested up to Shopclass 6.4.

## 0.4.0

### New
- The purge host is a list: a site answering on several names has each one purged, and
  Test purge proves each in turn.

### Fixed
- A site whose visitors arrive on a name other than the configured one — `www`, an alias,
  a proxy passing a different Host — verified against a host nobody uses while every real
  cached page went unpurged.

## 0.3.0

### New
- Settings page: endpoint, host, the three windows, **Test purge**, and the queue.
- Setup page printing the nginx configuration this install needs, filled in with its own
  host, scheme and nginx version.

### Changed
- Windows are capped at 3600s — past that the CSRF token cached inside a page outlives
  itself and every form on it starts reporting an expired session.
- The self-test counts STALE, UPDATING and EXPIRED as cached; requiring HIT failed it
  whenever an entry happened to be refreshing.

## 0.2.0

### New
- Purge on every content-change event, sent in the request that made the change.
- Retry queue for purges the origin could not be reached for, drained on `cron`.
- Self-test that primes, purges and re-checks a page before any TTL is lengthened.
- `nginx/shopclass-cache.conf` — the nginx side, verified against 1.31.3.
- `tests/run.sh` — standalone, no database or running site needed.

### Changed
- Only a URL a purge will name is held longer: a query string or permalinks being off
  keeps core's own window.

## 0.1.0

- Scaffold: hook wiring, TTL tiering behind the self-test gate, configuration defaults.
