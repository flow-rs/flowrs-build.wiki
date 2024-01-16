# Starting the required services

After the required services are started, the Grafana dashboard can be accessed at <http://localhost:3030/d/home/home>.

## Using the flow builder

If the flow builder is used for execution, the required services are started automatically.

When executing a flow via the builder some metrics are already presented, and the top left button next to "Metric Panel" will lead to the Grafana dashboard.

![](images/metrics-view-builder.png)

## Standalone

If not using the flow builder, the same docker compose file can be used to start the required services.
Only the runner and the builder services are not needed.

# Accessing metrics

The main metrics panel can be accessed via this link: <http://localhost:3030/d/flowrs-prometheus/flowrs-live-metrics>

Metrics only provide a rough estimate of the execution, and are not meant to be used for precise measurements.

# Reading traces

On the home dashbaord, the "Last flow execution traces" table shows the last flow executions.

![](images/trace-table.png)

Clicking on a trace id will open the details of the flow execution trace.

![](images/trace-overview.png)

When clicking the orange marked "Span filters" the span view can be filtered to only include spans of a certain type.
Also it can be filtered by attributes such as thread ids.

Clicking on a span, such as a debug node, opens a detailed view for that span.

![](images/trace-event.png)

This displays span related attributes, and events (log events), that occurred during the execution of the span.

# Guides for node developers

As a node developer, you can add metrics, logs and traces to your nodes.

## Metrics

The [metrics-rs/metrics](https://github.com/metrics-rs/metrics) crate can be used to expose custom metrics.

```rust
fn on_update(&mut self) -> Result<(), UpdateError> {
    // ...
    metrics::increment_counter!("custom.debug");
    // ...
}
```

## logs

The [rust-lang/log](https://github.com/rust-lang/log) crate can be used to log events.

```rust
fn on_update(&mut self) -> Result<(), UpdateError> {
    // ...
    log::info!("Hello from debug node");
    // ...
}
```

These log events will be printed to the console, and displayed as events in the trace view.

## traces

The [tokio-rs/tracing](https://github.com/tokio-rs/tracing) crate can be used to create custom spans and events.

```rust
fn on_update(&mut self) -> Result<(), UpdateError> {
    // custom span
    let _guard = tracing::info_span!("debug").entered();
    
    // custom event
    tracing::event!(tracing::Level::INFO, "Hello from debug node");

    // ...
    // _guard is dropped here, ending the span
}
```
