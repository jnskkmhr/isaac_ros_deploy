# Archived RSL-RL actor graphs

These graphs correspond to bundles in `../../policies_archive/`. Their adjacent JSON files retain checkpoint provenance.

The RFT actor (`hiwy2c7j`) uses one 1,000-value `policy` group. It concatenates ten samples per term in this order: angular velocity, projected gravity, seven-value velocity/heading command, relative joint positions, joint velocities, and previous actions. Each term runs oldest to newest; heading quaternions use wxyz within the actor observation.

`kyfj909z` uses the same 1,000-value observation layout as `hiwy2c7j`: ten samples per policy term, including the seven-value command, with wxyz heading quaternions.

`0s01bqjj` accepts `obs` with 2,020 values: current `policy` (100), followed by `student_history` flattened from `(30, 64)` in oldest-to-newest frame order. History channels are angular velocity, projected gravity, relative joint positions, and joint velocities. The graph includes the TCN encoder and actor; it requires no teacher or privileged inputs. The LEAPP bundle constructs this history from live measurements.

`ioo32x36` concatenates `policy` (930 values; ten samples per term) then `command` (seven current values). The heading quaternion within `command` uses wxyz order.

`lpwxe5i0` concatenates `policy` (930 values; ten samples per term) then `command` (seven current values). The heading quaternion within `command` uses wxyz order.
