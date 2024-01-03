# Continuous Integration

## External docker host

Proper Docker operations in a GH action worker, especially on on `macos`, are difficult. Our tests rely on this to test `omni_containers` and `omni_aws`. Previously, an attempt to run our own macros runner has been made, butit has been an operational challenge.

So, instead we deplor our own Docker host VPS, expose it over Tailscale and connect GitHub Actions to Tailscale.

### Setup

#### Setup Tailscale

Setup ACL:

```json
{
	"tagOwners": {
		"tag:ci":           ["autogroup:admin"],
		"tag:docker":       ["autogroup:admin"],
	},

	"acls": [
		{
			"action": "accept",
			"src":    ["autogroup:member"],
			"dst":    ["*:*"],
		},
		{
			"action": "accept",
			"src":    ["autogroup:member", "tag:ci"],
			"dst":    ["tag:docker:*"],
		},
		{
			"action": "accept",
			"src":    ["tag:docker"],
			"dst":    ["tag:ci:*"],
		},
	],

}
```

Create an authentication key:

![CleanShot 2024-01-03 at 14 51 43](https://github.com/omnigres/omnigres/assets/452/b74ed588-98a6-44e6-ab57-f9820fc322c6)


#### Installing Tailscale

Appropriate release from https://tailscale.com/download

Use the key from above `sudo tailscale up --authkey KEY`

TODO:

- [ ]: systemd integration

#### Configure Docker

After installing Docker, run: 

```shell
systemctl edit docker.service
```

Add:

```ini
[Service]
ExecStart=
ExecStart=/usr/bin/bash -c "/usr/bin/dockerd -H tcp://$(tailscale ip -4):2375 --containerd=/run/containerd/containerd.sock"
```

Run `systemctl daemon-reload && systemctl restart docker.service`


#### Use it in GitHub Action

```yaml
    - name: Tailscale
      uses: omnigres/tailscale-github-action@acfb679296986fae0eba66aadc3a9b40edfb287b #tailscale/github-action@v2
      with:
        oauth-client-id: ${{ secrets.TS_OAUTH_CLIENT_ID }}
        oauth-secret: ${{ secrets.TS_OAUTH_SECRET }}
        tags: tag:ci
```


