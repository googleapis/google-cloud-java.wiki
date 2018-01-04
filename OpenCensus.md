Google Cloud client libraries provide stats and traces with the use of the [OpenCensus][opencensus] instrumentation framework. Stats and trace collection is available from the following packages:

## Traces

In order to upload the collected traces, users need to register a trace exporter. OpenCensus provides support for various tracing backends including [Stackdriver Trace][st].

For example, in order to upload traces to Stackdriver Trace, register a trace exporter in your main program. The Stackdriver exporter requires you to [enable](https://console.cloud.google.com/apis/dashboard) the Stackdriver Trace API on the Cloud Console and enable [ADC](https://developers.google.com/identity/protocols/application-default-credentials) for auth.

```
import io.opencensus.exporter.trace.stackdriver.StackdriverExporter;

StackdriverExporter.createAndRegisterWithProjectId("google-cloud-project-id");
```

## Stats

OpenCensus automatically collects stats about the gRPC clients. In order to collect the recorded stats from the instrumented packages, you need to subscribe to the provided stats views.

Each package can provide its own views. There are also views provided from the gRPC. Users can also create new views based on the provided measures.

For example, subscribe to collect client request count:

```
import io.opencensus.contrib.grpc.metrics.RpcViewConstants;

Stats.getViewManager().registerView(RpcViewConstants.RPC_CLIENT_REQUEST_COUNT_VIEW);
```

Then, you can use the exporter of your choice to upload the collected stats to a metric collection backend.

As an example, in order to upload data to Stackdriver Monitoring, register the Stackdriver Monitoring exporter in your main program. The Stackdriver exporter requires you to [enable](https://console.cloud.google.com/apis/dashboard) the Stackdriver Monitoring API on the Cloud Console and enable [ADC](https://developers.google.com/identity/protocols/application-default-credentials) for auth.

```
import io.opencensus.exporter.stats.stackdriver.StackdriverStatsExporter;

StackdriverStatsExporter.createAndRegisterWithProjectId(
        "google-project-id",
        Duration.create(10, 0));
```

[opencensus]: http://opencensus.io
[st]: https://cloud.google.com/trace/