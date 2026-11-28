# Grafana dashboard with ros2_pulse topic rates

[ros2_pulse](https://github.com/TanayK07/ros2_pulse) counts the publishes and callbacks of every
topic in a process. Its `pulse-export` serves them as Prometheus metrics, labelled with the `pid` of
the process. This example puts those rates in one Grafana dashboard next to the procstat CPU and
memory of the same processes. When a rate drops, you can see whether the process was starved or
just stopped publishing.

The files are in
[`examples/ros2_pulse_dashboard/`](https://github.com/Bart-van-Ingen/resource_diagnostics_monitor/tree/main/examples/ros2_pulse_dashboard):

| File                        | What it is                                         |
| --------------------------- | -------------------------------------------------- |
| `telegraf_ros2_pulse.conf`  | the default `telegraf.conf` with the changes below |
| `prometheus.yml`            | a minimal Prometheus config that scrapes telegraf  |
| `ros2_pulse_dashboard.json` | the Grafana dashboard                              |

## How it works

There is still one telegraf, the one the monitor launches. It only gets a different config file.
That config writes to the unix socket exactly as the default one does, and also serves procstat and
the ros2_pulse metrics on a Prometheus endpoint:

```text
procstat, cpu, mem, disk, sensors --\            /--> outputs.socket_writer --> resource monitor --> ROS topics
                                     +-> telegraf
pulse-export :10061 (ros2_pulse) ---/            \--> outputs.prometheus_client :9273 --> Prometheus --> Grafana
```

The socket output gets the same metrics with the same tags as with the default config, so the ROS
topic names of the monitor do not change. Two lines on `outputs.socket_writer` take care of that:

- `tagexclude = ["pid"]` removes the `pid` tag that procstat now adds. Without it, every procstat
  topic would get the pid appended, for example `procstat/my_node/4242`.
- `namedrop = ["prometheus*"]` keeps the ros2_pulse metrics out of the socket.
  `inputs.prometheus` names all of them `prometheus`, and their `topic` label (`/scan`) would end
  up in the ROS topic name.

`outputs.prometheus_client` only passes `procstat` and `prometheus`, so cpu, mem, disk and sensors
stay on the socket only.

## Changes to the default config

These are all the lines that differ from `resource_diagnostics_utils/config/telegraf.conf`. In the
example file they are marked with `# added for ros2_pulse` or `# changed for ros2_pulse`.

```diff
 [[inputs.procstat]]
 pattern = ".*__node.*"  # Match all ROS node processes
 fieldinclude = ["cpu_time","cpu_usage","memory_usage"]
-tag_with = ["cmdline"]
+tag_with = ["cmdline", "pid"]
 pid_finder = "native"
 tagexclude = ["host", "pattern", "process_name"]

+[[inputs.prometheus]]
+  interval = "1s"
+  urls = ["http://127.0.0.1:10061/metrics"]
+  metric_version = 2
+  tagexclude = ["host", "url"]

 [[outputs.socket_writer]]
   address = "unix:///tmp/metric_collector.sock"
   data_format = "json"
   json_timestamp_units = "1ns" # Do not change, since nanoseconds is what the ros2 node expects
+  tagexclude = ["pid"]
+  namedrop = ["prometheus*"]

+[[outputs.prometheus_client]]
+  listen = ":9273"
+  metric_version = 2
+  namepass = ["procstat", "prometheus"]
+  expiration_interval = "10s"
+  collectors_exclude = ["gocollector", "process"]
```

The scrape runs every second instead of every 100 ms, because `pulse-export` reads the probe logs
once per second. `metric_version = 2` is set on both prometheus plugins, so the ros2_pulse metrics
come out with their own names and labels, and procstat comes out as
`procstat_cpu_usage{node_name, pid}` and so on.

If you already have your own telegraf config, add the same lines to it.

## Running it

1. Start your nodes with the ros2_pulse probe and run `pulse-export`, see the
   [ros2_pulse export docs](https://github.com/TanayK07/ros2_pulse/blob/main/docs/EXPORT.md).
1. Launch the resource monitor with the example config. The file is not installed, so pass the path
   in your source checkout:

    ```bash
    ros2 launch resource_diagnostics_monitor_bringup resource_diagnostics_monitor_py_launch.py \
        telegraf_config_path:=$HOME/ros2_ws/src/resource_diagnostics_monitor/examples/ros2_pulse_dashboard/telegraf_ros2_pulse.conf
    ```

    The C++ launch file and the single node launch files take the same `telegraf_config_path`
    argument.

1. Point Prometheus at telegraf with `examples/ros2_pulse_dashboard/prometheus.yml`, or add its
   scrape job to your own config.
1. Import `examples/ros2_pulse_dashboard/ros2_pulse_dashboard.json` in Grafana and pick the
   Prometheus datasource.

The `node` and `pid` variables filter all panels, so one process can be followed through its topic
rates, CPU and memory. Only processes matched by the procstat `pattern` (`__node` in the command
line) have CPU and memory data.

A few things to know:

- The order does not matter. While `pulse-export` is not running, telegraf logs a failed scrape
  every second and keeps writing to the socket.
- Port 9273 has to be free. If telegraf cannot listen on it, telegraf exits at startup, and the
  monitor gets no metrics either.
- If you change `socket_path`, change the `outputs.socket_writer` address in this file too, the
  same as for the default config.
