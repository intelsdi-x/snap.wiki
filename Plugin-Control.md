The Pulse Daemon's plugin control component manages the plugins with which pulsed communicates.

### Metric Collection Caching

The Pulse Daemon caches the data which is being collected by collector plugins for a configurable interval.  This is done so that if more than one task aligns within the interval on overlapping metrics, the agent can avoid superfluous calls to the plugin.

By default, the cache interval is 500ms, but this is configurable.  To change the cache interval, use the `--cache-expiration` switch when starting the daemon.

#### Future work

It is possible to surface up from a plugin a desired cache interval.  In the future, this option may be configurable via `plugin.PluginMeta` when authoring a plugin.