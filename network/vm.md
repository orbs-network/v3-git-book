---
description: "Orbs VM is a dedicated, decentralized virtual machine, like AWS EC2, that runs always on Docker services on the Orbs network validators."
---

# Orbs VM

Orbs VM runs always on Docker services, in any language, on dozens of independent Orbs validators, orchestrated by the protocol. It is harder to use than [Orbs Lambda](lambda.md) but more flexible.

## What Orbs VM is

Orbs VM adds to L1 smart contracts what their sandbox cannot do ([Execution services](execution-services.md)), without a centralized backend. Validators and the L3 stack are described in [How Orbs L3 works](../network.md).

- **Any language.** Go, C++, Rust, JavaScript, Python, Java or anything that runs in a standard Docker image.
- **Always on.** Services are not event driven and never go dormant; event logic lives in the container, for example reading every new block on the chains you watch.
- **Example uses.** The same as [Orbs Lambda](lambda.md#what-orbs-lambda-is). Anything Orbs Lambda does, Orbs VM can do; Orbs Lambda itself runs on Orbs VM.

Try Orbs Lambda first; use Orbs VM when the service must be always on or needs dependencies outside JavaScript. Check with the Orbs team through [Get help](../help.md) before starting a new deployment.

## Build a service

1. **Install** Docker and Git; open a free Docker registry account (DockerHub recommended) and a GitHub account.
2. **Pick a unique ID** of lowercase letters, numbers and dashes that starts with `vm-`, for example `vm-unique-example`. Check that it is free in [mainnet.json](https://github.com/orbs-network/mainnet-deployment/blob/main/mainnet.json).
3. **Implement** the service as one Docker image, ideally based on the official Alpine Linux image.
4. **Test** it locally, then **push** the image to a public registry.
5. **Deploy** with a pull request to the official Orbs repo on GitHub; errors and feedback appear on the pull request. [CONFIRM: Orbs VM deployment repo and process, the v3 page was empty]
6. **Monitor** the service on the [network status page](https://status.orbs.network).

The image needs working directory `/opt/orbs`, an executable entry point at `/opt/orbs/service`, a Docker health check and a status file at `/opt/orbs/status/status.json`. This v3 docs example builds a Node.js service on Alpine Linux:

{% code title="Dockerfile" %}
```docker
FROM node:16-alpine

# standard working directory
WORKDIR /opt/orbs

# install your app
COPY package*.json ./
RUN npm install
COPY dist ./dist
CMD [ "npm", "start" ]

# install healthcheck based on status.json
COPY ./healthcheck.sh ./
COPY ./healthcheck.js ./
HEALTHCHECK CMD /opt/orbs/healthcheck.sh

# install entry point executable
COPY ./entrypoint.sh /opt/orbs/service
```
{% endcode %}

`entrypoint.sh` contains `#!/bin/sh` and `npm start`; without `/opt/orbs/service` the container does not start. You may create subdirectories inside `/opt/orbs`, which the orchestrator mounts.

## Health check and status.json

Docker runs the health check roughly every 30 seconds; exit code 0 means healthy. Three non zero results in a row restart the container, and an image that never becomes healthy risks not being run. In the v3 example, `healthcheck.sh` runs `node ./healthcheck.js`, which fails when `status.json` is more than 5 minutes old:

{% code title="healthcheck.js" %}
```javascript
const fs = require('fs');

try {
  // read json file to JS Object
  const status = JSON.parse(fs.readFileSync('./status/status.json').toString());

  // check how many seconds ago since the file was written
  const updatedAgoSeconds = (new Date().getTime() - new Date(status.Timestamp).getTime()) / 1000;
  
  // return error in case it hasn't been written in the last 5 minutes
  if (updatedAgoSeconds > 5 * 60) {
    console.log(`Timestamp was not updated in status.json for ${updatedAgoSeconds} seconds.`);
    process.exit(128);
  }
} catch (err) {
  // exception throws in the following cases:
  // - status/status.json does not exist
  // - status/status.json does not follow expected json format
  console.log(err.stack);
  process.exit(0); // don't restart in this case, maybe service isn't ready
}
// all good
process.exit(0);
```
{% endcode %}

The service writes `./status/status.json` every 30 seconds to 5 minutes. Its contents are public on the status page.

{% code title="status/status.json" %}
```json
{
    "Error": "Ether balance is running low, current value 0.123 ETH",
    "Status": "EthSyncStatus = operational, VcSyncStatus = in-sync, EtherBalance = 0.123 ETH",
    "Timestamp": "2020-03-19T11:50:21.0846185Z",
    "Payload": {
        "Version": {
            "Semantic": "v1.3.1"
        },
        "CustomFieldsGoHere": 17,
        "MoreCustomFields": "any data type"
    },
    "Config": {
        "InputArg1": "value1",
        "InputArg2": "value2"
    }
}
```
{% endcode %}

| Field | Meaning |
| --- | --- |
| Error | Only while there is an error (remove when it clears). The service shows yellow on the status page. |
| Status | Always present; a short sentence of key metrics. |
| Timestamp | Last update, ISO format, used to check freshness. |
| Payload.Version.Semantic | Running code version, to spot upgrade issues across nodes. |
| Config | Input arguments given at startup, for debugging. |

## Limits and environment

| Item | Limit |
| --- | --- |
| CPU architecture | `x86_64`; support the `amd64` image variant. |
| Memory | 500MB of RAM max. Memory is a cache only; the service can restart any time. |
| Disk | Persistent storage up to 1GB per node. Validators can change, so sync important data across nodes or use decentralized storage. |
| CPU | For I/O bound work. Over 20% of an average cloud core for long periods risks termination; spread heavy CPU and disk work over time. |
| Ports | Containers can listen and make outgoing requests; port mapping is set at deployment. |
| Logs and secrets | stdout logs are public on the status page. Code and data are public; never store secrets. |

## Original v3 pages

This page merges the 12 Orbs VM v3 pages (What is Orbs VM? through status.json), which forward here. The empty pages Testing locally, Deploying to production and Analyzing execution were removed.
