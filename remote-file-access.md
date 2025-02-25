# Remote file access

As of version 0.3.0, bas-apres can now access data held on remote cloud storage platforms.  See the repo [README](https://github.com/antarctica/bas-apres) for details.

## Development and testing

It is useful during development to have access to remote files to test this functionality.  There are a number of ways we can provide this.

### Locally using LocalStack

The [LocalStack](https://www.localstack.cloud/) software allows us to run an AWS compatible stack on the local machine.  See [Deploy LocalStack](deploy-localstack) for details of a such a deployment.  Once set up, we can read a test file like so:

```bash
$ read_apres -o '{"anon": true, "endpoint_url": "http://localhost:4566"}' s3://apres-tests/short-test-data.dat
```

### Using Amazon S3 and Google Cloud Storage (GCS) hosted files

The invocation is similar to that above, except that as the file is hosted on real Amazon S3/GCS infrastructure, we don't need to specify the `endpoint_url`:

```bash
$ read_apres -o '{"anon": true}' s3://<bucket>/apres-data.dat
$ read_apres -o '{"anon": true}' gs://<bucket>/apres-data.dat
```

## Suppressing GCS warnings when accessing files

Some combination of `bas-apres` (0.3.0), `fsspec` (2024.10.0), and `gcsfs` (2024.10.0) causes several warnings to be emitted when accessing files on GCS.  These are warnings though, so it does eventually work as expected.  However, to suppress these warnings, we can take a number of approaches.  In order of best approach first, these are:

Possibly updating the above packages may resolve this, at some point?

In application-specific code, set the log level to greater than `WARNING` for the appropriate google modules:

```bash
    logger = logging.getLogger('google.auth.compute_engine._metadata')
    logger.setLevel(logging.ERROR)
    logger = logging.getLogger('google.auth._default')
    logger.setLevel(logging.ERROR)
```

As the modules share a hierarchy, we can simplify this to:

```bash
    logging.getLogger('google.auth').setLevel(logging.ERROR)
```

Set the logging level to greater than `WARNING` for all loggers at the command line.  All the bas-apres CLI utilities support this:

```bash
$ LOGLEVEL=ERROR read_apres -o '{"anon": true}' gs://<bucket>/apres-data.dat
```

Send all `stderr` to the bit bucket!

```bash
$ read_apres -o '{"anon": true}' gs://<bucket>/apres-data.dat 2> /dev/null
```
