# Encryption

The communication between the Pulse Daemon and the plugins is encrypted by default.  Should you want to disable the encrypted communication, when authoring a plugin, use the `Unsecure` option for your plugin's meta:
```go
//Meta returns the metadata for the plugin
func Meta() *plugin.PluginMeta {
	return plugin.NewPluginMeta(Name, Version, Type, ct, ct2, plugin.Unsecure(true))
}
```

### How it works:

##### Stage 1: Plugin Start Up

![stage1](https://cloud.githubusercontent.com/assets/1194436/10084248/462ef6f2-62b7-11e5-8c4c-660f1cb815c4.png)

1. Generate asymmetric key pair 
2. Trade public keys

##### Stage 2: Symmetric Key Exchange

![stage2](https://cloud.githubusercontent.com/assets/1194436/10084281/72acc218-62b7-11e5-9600-fce073933267.png)

1. Daemon generates a key
2. Daemon encrypts key with the plugin’s public key
3. Daemon delivers encrypted key via `SetKey()` RPC call

##### Stage 3: Encrypted Communication via Symmetric Key

![stage3](https://cloud.githubusercontent.com/assets/1194436/10084316/aa1d2738-62b7-11e5-8cd7-38ebe1497c7e.png)

___Legend:___

![legend](https://cloud.githubusercontent.com/assets/1194436/10084354/e6a2a7f0-62b7-11e5-8b75-dabc7a94b6ff.png)
