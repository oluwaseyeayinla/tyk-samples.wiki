## Self Managed Setup

Tyk’s Self-Managed setup is the deployment and orchestration of the gateway along with any other Tyk stack on your infrastructure e.g. Bare Metal, AWS AMI, Docker, Kubernetes etc.

> Note: Refer to self managed setup for hybrid cloud deployments
> Since major parts of the troubleshooting takes place on the gateway, a self managed setup in this case could also mean that you have deployed the control plane comprised of the dashboard, MDCB and management gateway) in Tyk cloud but are using your own gateways deployed in your environment of choice (onPrem, Alibaba, Azure, AWS, Cloudflare, Digital Ocean, GCP etc.).

TL;DR Take a look at the [checklist](#on-prem-setup-checklist)

especially if using sharded gateways. 

Can you review your tyk.conf for the [port configured](https://tyk.io/docs/tyk-oss-gateway/configuration/#listen_port) ?

If that doesn't help, can you enable [track_404_logs](https://tyk.io/docs/tyk-oss-gateway/configuration/#track_404_logs) to your tyk.conf, restart the gateway and make the call to the API definition again. 

Check the gateway logs afterwards to reveal if Tyk is receiving the requests at all and will provide further insight as to what the problem could be. You can also set [log_level](https://tyk.io/docs/tyk-oss-gateway/configuration/#log_level) to debug for verbose logs.

### Self Managed Setup Checklist
- Verify you are indeed calling the right endpoint on the gateway. Check the `host` and the `port` values.
- Review your gateway configuration. Ensure your environment variables are not overriding the config file.
- Inspect the list of APIs loaded on the gateway and confirm the desired API definition is present. Use the gateway REST API (tyk/apis) to reveal your API definition is loaded. If it's not, then ensure your API definition is not segmented with tags ([sharding](https://tyk.io/docs/advanced-configuration/manage-multiple-environments/with-tyk-multi-cloud/)). If in RPC mode, then peruse the gateway logs for duplicate APIs when loaded on startup.
- Enable [track_404_logs](https://tyk.io/docs/tyk-oss-gateway/configuration/#track_404_logs) on the gateway and examine the gateway logs for the proxied resource path
- Look up the logs in the Log Browser and analyse the response details. If `latency` is greater than zero, Tyk successfully proxied the request upstream. 
- Audit your API definition configuration. 
  - Check if `strip_listen_path` is desired. Also, test if `disable_strip_slash` does not interrupt the final resource path. 
  - Investigate the `port`, `protocol`, `domain`, `listen_path`, `version` and external/internal state of API definition.
  - Validate your upstream, middleware or proxy configurations. Inject a dummy upstream with lean configurations to verify there are no issues. 
- If all fails, then kindly open a support request and share the response result, the request details, and any accompanying gateway logs along with your API definition.


## Cloud Setup

Tyk Cloud setup is the deployment of everything you need to to manage your global API ecosystem: the gateway, the dashboard, the developer portal, UDG and MDCB all in a flexible, powerful and highly scalable environment. This fully managed cloud API Management solution is available in the US, UK, Germany & Singapore.

TL;DR Take a look at the [checklist](#cloud-setup-checklist)

### Cloud Setup Checklist
- Verify you are indeed calling the edge gateway/ingress and not the management (control plane/dashboard) endpoint. Check the `host` and the `port` values.
- Confirm there isn't a [Tyk cloud outage](https://status.tyk.io/). Simply calling the [liveliness health check](https://tyk.io/docs/planning-for-production/ensure-high-availability/health-check/#configure-health-check) endpoint should reveal the result.
- Review your plan and verify you are not exceeding your quota.
- Audit your API definition configuration. 
  - Ensure your API definition is tagged for [sharding](https://tyk.io/docs/advanced-configuration/manage-multiple-environments/with-tyk-multi-cloud/#tag-an-api-for-a-shard-using-the-dashboard). Check the segment tags (node segmentation) in the advanced options.
  - Check if `strip_listen_path` is desired. Also, test if `disable_strip_slash` does not interrupt the final resource path. 
  - Investigate the `port`, `protocol`, `domain`, `listen_path`, `version` and external/internal state of API definition.
  - Validate your upstream, middleware or proxy configurations. Prototype or inject a dummy upstream with lean configurations to verify there are no issues. 
- If all fails, then kindly open a support request and share the response result, the request details, your API definition along with the full cloud URL of your deployment(s) with the issue (screen showing the control plane and ingress endpoints). 