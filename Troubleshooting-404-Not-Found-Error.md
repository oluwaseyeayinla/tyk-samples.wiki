## On Prem Setup

TL;DR Take a look at the [checklist](#checklist)

especially if using sharded gateways. 

Can you review your tyk.conf for the [port configured](https://tyk.io/docs/tyk-oss-gateway/configuration/#listen_port) ?

If that doesn't help, can you enable [track_404_logs](https://tyk.io/docs/tyk-oss-gateway/configuration/#track_404_logs) to your tyk.conf, restart the gateway and make the call to the API definition again. 

Check the gateway logs afterwards to reveal if Tyk is receiving the requests at all and will provide further insight as to what the problem could be. You can also set [log_level](https://tyk.io/docs/tyk-oss-gateway/configuration/#log_level) to debug for verbose logs.

### Checklist
- Verify you are indeed calling the right endpoint on the gateway. Check the `host` and the `port` values.
- Review your gateway configuration. Ensure your environment variables are not overriding the config file.
- Inspect the list of APIs loaded on gateway and confirm the desired API definition is present. Use the gateway REST API reveal your API definition is loaded.
- Enable [track_404_logs](https://tyk.io/docs/tyk-oss-gateway/configuration/#track_404_logs) on the gateway and examine the logs if the final resource path exist? Verify the path proxied upstream
- Audit your API definition configuration. 
  - Check if `strip_listen_path` is desired. Also check if . 
  - Investigate the `port`, `domain`, `listen_path`, `version` and external/internal state of API definition.
  - Validate your upstream, middleware or proxy configurations. Inject a dummy upstream with lean configurations to verify there are no issues. 


## Cloud Setup