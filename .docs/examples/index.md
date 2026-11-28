# Examples

Setups that build on the resource monitor. Each one lives in `examples/` in the repository and is
not installed by colcon.

- [Grafana dashboard with ros2_pulse topic rates](ros2_pulse_dashboard.md): the telegraf that the
  monitor starts also feeds a Grafana dashboard, with topic rates from
  [ros2_pulse](https://github.com/TanayK07/ros2_pulse) next to the CPU and memory of the same
  processes.
