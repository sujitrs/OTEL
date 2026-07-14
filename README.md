# OTEL
How to setup Otel collector and push data to Grafana for Visualisation

## Steps for Otel Collector configuration

### Step 1 : Gather Grafana Cloud Credentials
1. Gather Grafana Cloud CredentialsLog in to your Grafana Cloud Portal.
2. Find the stack you want to use and click Details on the OpenTelemetry connection card.
3. Note down the following information:
  -   OTLP Endpoint (e.g., [https://otlp-gateway-prod-us-central-0.grafana.net/otlp](https://otlp-gateway-prod-us-central-0.grafana.net/otlp))
  -   Instance ID / Username (typically a 6-digit or 7-digit number)
4. Click Generate Token (or Access Policy Token) and copy the generated secret key.

### Step 2 : Update /etc/otelcol/config.yaml

1. Open your Collector configuration file and update the `extensions` , `exporters`, and `service` sections to incorporate the Grafana Cloud backend.

~~~
extensions:
  # 1. Define Basic Authentication using your Grafana credentials
  basicauth/grafana:
    client_auth:
      username: "YOUR_GRAFANA_INSTANCE_ID"   # Replace with your Instance ID
      password: "YOUR_GRAFANA_API_TOKEN"    # Replace with your generated token

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:

exporters:
  # 2. Configure the HTTP OTLP Exporter pointing to Grafana Cloud
  otlphttp/grafana:
    endpoint: "https://otlp-gateway-prod-us-central-0.grafana.net/otlp" # Replace with your endpoint
    auth:
      authenticator: basicauth/grafana

service:
  extensions: [basicauth/grafana] # Activate the auth extension
  pipelines:
    metrics:
      receivers: [otlp] # Add postgresql and nginx here if applicable
      processors: [batch]
      exporters: [otlphttp/grafana]
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlphttp/grafana]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlphttp/grafana]
~~~

    Note on Endpoints: Grafana Cloud's universal OTLP endpoint uses the HTTP OTLP exporter (otlphttp). Make sure your endpoint string does not include trailing signals like /v1/metrics, as the standard otlphttp exporter appends signal paths automatically.

### Step 3: Restart and Validate

Apply the changes by restarting your systemd service:
~~~
sudo systemctl restart otelcol
~~~

Check the live system logs to verify the Collector connects without any authentication or endpoint errors:
~~~
sudo journalctl -u otelcol -f
~~~

### Step 4: Verify Data in Grafana
1. Navigate back to your Grafana Cloud instance.
2. Go to Explore from the sidebar menu.
3. Select your corresponding data sources (grafanacloud-xxx-prom for metrics, grafanacloud-xxx-traces for traces, or grafanacloud-xxx-logs for logs) to see the telemetry streaming in.


## Steps for configuring OTEL collector with NGINX
The OpenTelemetry Collector reads metrics from Nginx's internal status page. You must enable this module in Nginx first.

#### Step 1: Open your Nginx configuration file (either your main config or one of your active site blocks in /etc/nginx/sites-available/):

~~~
sudo nano /etc/nginx/sites-available/default
~~~

#### Step 2: Add a location `/nginx_status` block inside your `server` block:

~~~
server {
    listen 80;
    server_name localhost;

    location /nginx_status {
        stub_status on;
        allow 127.0.0.1;   # Only allow local requests (like the OTel collector)
        deny all;          # Deny everyone else
    }
}

~~~
##### Step 3: Save the file (Ctrl+O, Enter, Ctrl+X), test the configuration, and restart Nginx:

~~~
sudo nginx -t
sudo systemctl restart nginx
~~~
