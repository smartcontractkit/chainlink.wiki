When interacting with the running node, you will need to have your `USERNAME` and `PASSWORD` environment variables set. We use [direnv](https://github.com/direnv/direnv/) to automatically set these per-directory.

You can manually set them by running

```bash
export USERNAME=chainlink
export PASSWORD=twochains
```

In order to run `chainlink` commands, you will need to install the binary:

```bash
make install
```

You can now add JobSpecs

```bash
chainlink c internal/fixtures/web/hello_world_job.json
```

View JobSpecs

```bash
chainlink s $JOBID
```

Start JobRuns

```bash
chainlink r $JOBID
```