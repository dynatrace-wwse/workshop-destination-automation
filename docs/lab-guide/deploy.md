# Deploy

Deployment uses Red Hat Ansible Automation Platform to configure platform objects and deliver both observability components and the AI application stack.

## Objectives

- Configure Ansible Controller and EDA objects for the workshop.
- Deploy Dynatrace apps and API settings.
- Deploy EdgeConnect and OneAgent.
- Build and deploy the easyTravel AI Travel Advisor stack using Podman workflows.

## Step 1: Create Ansible Automation Platform Service Account User

Before running deployment automation, create and validate the `aap-service-account` user on the RHEL host.

Reference guide:
[ansible/deploy/docs/aap-service-account-setup.md](https://github.com/dynatrace-wwse/workshop-destination-automation/blob/main/ansible/deploy/docs/aap-service-account-setup.md){target="_blank"}

!!! note "Verifying linger"
    After running `sudo loginctl enable-linger aap-service-account`, the success check is `LINGER = yes` (for example, `loginctl show-user aap-service-account -p Linger`).  `STATE` showing `active` rather than `lingering` is normal while you have an open session as that user.

## Step 2: Configure Ansible Automation Platform and EDA

Run the bootstrap playbooks from the ansible directory.

??? tip "Workshop Participant Count"
    By default, a single workshop participant user login is created.  You can change the number of participant user logins created by setting the environment variable `AAP_PARTICIPANT_COUNT`.
    For example, you can generate `5` participant user logins using:

    ```
    export AAP_PARTICIPANT_COUNT=5
    ```

    You'll find the credentials in the `/tmp/workshop-destination-automation-passwords/` directory (by default).

Deploy Automation Execution (Automation Controller) objects:

```bash
cd ~/workshop-destination-automation/ansible
ansible-playbook deploy/playbooks/configure_aap.yml
```

Deploy Automation Decisions (Event-Driven Ansible) objects:

```bash
ansible-playbook deploy/playbooks/configure_eda.yml
```

After playbook completion, review credentials and inventory objects in the Ansible web UI.  You'll need to manually update the following credentials in the UI.

**Apply Credentials via UI**

- aap-service-account

![aap-service-account](../assets/images/aap-credential-aap-service-account.png)

- destination-automation-dynatrace-monaco

![dynatrace monaco](../assets/images/aap-credential-dynatrace-monaco.png)

- destination-automation-dynatrace-oauth

![dynatrace oauth](../assets/images/aap-credential-dynatrace-oauth.png)

- destination-automation-dynatrace-oneagent

![dynatrace oneagent](../assets/images/aap-credential-dynatrace-oneagent.png)

- destination-automation-dynatrace-otlp

![dynatrace otlp](../assets/images/aap-credential-dynatrace-otlp.png)

**Dynatrace URL formats**

!!! warning "No trailing slash, no extra path"
    The URL in every Dynatrace credential must be the bare tenant URL, with **no trailing slash and no extra path**.  A trailing slash can break API and OAuth token requests (for example, the EdgeConnect job fails at "Obtain OAuth access token for EdgeConnect API").

The classic tenant URL domain depends on the type of environment:

| Environment | Classic URL |
|---|---|
| Live | `https://<ENV_ID>.live.dynatrace.com` |
| Sprint | `https://<ENV_ID>.sprint.dynatracelabs.com` |
| Dev | `https://<ENV_ID>.dev.dynatracelabs.com` |

Use the classic URL for `destination-automation-dynatrace-oneagent` (`oneagent_environment_url`).

!!! tip "Debugging OneAgent download failures"
    The "Download OneAgent installer" task hides its output with `no_log`.  If the OneAgent job fails there, check the output of the **"Verify download result"** task instead, which shows the real error.  `HTTP Error 403: Forbidden` points to a bad token or URL, and `Name or service not known` means the hostname in the URL is wrong.

**Monaco credential: platform URL and token**

The `destination-automation-dynatrace-monaco` credential needs different values from the OneAgent credential.  It requires the **platform (apps) URL**, not the classic URL, and a **platform token**.  They are passed to the job as environment variables:

| Field | Value |
|---|---|
| `DT_PLATFORM_URL` | Platform URL, for example `https://<ENV_ID>.sprint.apps.dynatracelabs.com` (sprint) or `https://<ENV_ID>.apps.dynatrace.com` (live) |
| `DT_PLATFORM_TOKEN` | The platform token created for Monaco in [Prerequisites](prerequisites.md#dynatrace-tokens-and-credentials), with the scopes listed there |

Using the classic URL fails with `Environment URL not matching expected Platform URL pattern`.  If either variable is missing, Monaco fails with `environment variable "DT_PLATFORM_URL" could not be found`.

**Create Job Template Domains (optional, recommended)**

Ansible Web UI -> Automation Execution (Automation Controller) -> Templates: Configure Domains (🔧 wrench icon)

- Name: Dynatrace
    - Labels: dynatrace
- Name: App
    - Labels: app

![Domains](../assets/images/aap-template-domains.png)

## Step 3: Deploy Dynatrace Components

Launch the relevant Ansible job templates below.  Run them **one at a time**, in the order listed, and wait for each job to succeed before starting the next.

!!! warning "Monaco must succeed before you create the OpenPipeline routes"
    The OpenPipeline routing rules you create later in this step point to pipelines that the Monaco job creates.  Do not create the routes until `destination-automation-deploy-dynatrace-monaco` has completed successfully **and** you have confirmed the pipelines exist in Dynatrace.

- Dynatrace AppEngine apps
    - `destination-automation-deploy-dynatrace-apps`
- Dynatrace API config objects
    - `destination-automation-deploy-dynatrace-api-config`
    - Contains objects that aren't currently supported by Monaco
- Dynatrace Monaco project
    - `destination-automation-deploy-dynatrace-monaco`
    - Requires the `destination-automation-dynatrace-monaco` credential to have both `DT_PLATFORM_URL` (platform URL) and `DT_PLATFORM_TOKEN` set, as described in [Step 2](#step-2-configure-ansible-automation-platform-and-eda)
    - After the job finishes, **verify the pipelines were created** (see below).  A job that completes without errors but creates nothing usually means Monaco could not read these two variables.  Check the job output for `environment variable "DT_PLATFORM_URL" could not be found`
- Dynatrace EdgeConnect (when private network connectivity requires it)
    - `destination-automation-deploy-dynatrace-edgeconnect`
    - Verify you're using the correct value of `dynatrace_edgeconnect_oauth_endpoint` variable
    - If the job fails at "Obtain OAuth access token for EdgeConnect API", the output is hidden by `no_log: true`.  The most likely cause is a trailing slash in the URL of the credential.  Remove it (see "Dynatrace URL formats" in [Step 2](#step-2-configure-ansible-automation-platform-and-eda)), check the `dynatrace_edgeconnect_oauth_endpoint` value, and rerun the job.  You can also test the token request manually with `curl`, using the same client ID, client secret and endpoint.
- Dynatrace OneAgent on workshop host
    - `destination-automation-deploy-dynatrace-oneagent`

**Configure OpenPipeline Routing Tables (Manually):**

Routing rules are created in Dynatrace, not in Ansible.

1. In Dynatrace, go to **Settings** → **Process and contextualize** → **OpenPipeline**, then open the **Logs**, **Spans**, or **Business events** page.
2. Open the **Pipelines** tab and confirm the pipelines exist (for example `destination-automation-logs`).  If they are missing, the Monaco job did not deploy.  Go back and fix that job first.
3. Open the **Dynamic routing** tab and add a new route using the name, matching condition and pipeline listed below.

!!! note
    Do not use the **Ingest sources** tab.  It is the default view and only lists data sources.

OpenPipeline routing tables are comprehensive for the environment.  If existing rules exist in the routing table, applying a new configuration with Monaco will delete/overwrite the existing rules.  To avoid this behavior, for now, routing table rules need to be created manually.

Logs:

- Name: 

```
destination-automation-logs
```

- Matching Condition: 

```
matchesValue(dt.host_group.id,"destination-automation")
```

- Pipeline: destination-automation-logs

Spans:

- Name: 

```
destination-automation-spans
```

- Matching Condition: 

```
matchesValue(dt.host_group.id,"destination-automation")
```

- Pipeline: destination-automation-spans

BizEvents:

- Name: 

```
destination-automation-bizevents
```

- Matching Condition: 

```
matchesValue(dt.host_group.id,"destination-automation")
```

- Pipeline: destination-automation-bizevents

Here is an example routing table for logs:
![OpenPipeline Routing Logs](../assets/images/dynatrace-openpipeline-logs-routing.png)

**Enable Workflows Authorization:**

Open the Workflows app.  In the top right corner, click on the gear icon, then Authorization Settings.  Enable all Primary Permissions.  Enable all Secondary Permissions.  Click Save.

![Workflow Authorization](../assets/images/dynatrace-workflow-authorization.png)

## Step 4: Deploy the AI Travel Advisor Application

Run the workshop app deployment workflow template from Ansible Automation Platform:

`destination-automation-workflow-deploy-app-clean`

This workflow template will perform the following:

![Workflow](../assets/images/aap-deploy-app-workflow-template-job.png)

- Remove the app if it already exists
- Remove the images if they already exist
- Build new app images
- Deploy the app as rootless podman containers
- Verify health endpoints and access

Access the app on port 80 (HTTP) of your public hostname (FQDN or IP).  The EC2 security group needs an inbound rule for TCP port 80.

**Troubleshooting the deployment**

The workflow page only shows a graph.  To see the log, open the failed node (for example `deploy-app`) and view its job output, or find that job under **Jobs**.

??? failure "Weaviate image pull fails (Docker Hub rate limit)"
    Error: `Can't pull image cr.weaviate.io/semitechnologies/weaviate:1.30.1 ... toomanyrequests: You have reached your unauthenticated pull rate limit.`

    The image is served through Docker Hub, and the host hit the anonymous pull limit.  Logging in to `docker.io` alone does not help, because Podman stores credentials per registry hostname and the playbook pulls from `cr.weaviate.io`.

    Create a Docker Hub account and a personal access token, log in as the service account, pull from Docker Hub, and tag the image with the name the playbook expects:

    ```bash
    mkdir -p ~/.config/containers
    podman login docker.io --authfile ~/.config/containers/auth.json
    podman pull docker.io/semitechnologies/weaviate:1.30.1
    podman tag docker.io/semitechnologies/weaviate:1.30.1 cr.weaviate.io/semitechnologies/weaviate:1.30.1
    podman images | grep weaviate
    ```

    Then relaunch **only the failed job**.  The workflow removes images first, so rerunning the whole workflow would delete the image you just tagged.  In AAP, relaunch the individual `deploy-app` job from **Jobs**, or use the workflow's **Relaunch failed nodes** option if it is offered.

    In a workshop where many hosts share one IP, consider pre-pulling or mirroring the image.

??? failure "Nginx cannot bind port 80"
    Error: `Container travel-advisor-nginx exited with code 126 with rootlessport cannot expose privileged port 80 ... (currently 443).`

    Rootless Podman can only bind ports at or above `net.ipv4.ip_unprivileged_port_start`, a Linux kernel setting on the host (not an EC2 setting).  Set it to `80` as described in [Provision, Step 1](provision.md#step-1-prepare-the-rhel-9-workshop-host), verify with `sysctl net.ipv4.ip_unprivileged_port_start` (it must show `80`), then relaunch the `deploy-app` job.

![easyTravel AI Travel Advisor](../assets/images/easytrave-ai-travel-advisor-home.png)

## Validation

- [ ] Dynatrace components are installed and authenticated
- [ ] OneAgent reports data from the workshop host
- [ ] App stack is reachable and healthy
- [ ] Ansible workflows complete without failed tasks

Continue to [Observe and Automate](observe-and-automate.md).
