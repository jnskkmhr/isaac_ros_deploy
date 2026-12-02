# RSL-RL actor ONNX exports

Generated with `OnPolicyRunner.export_policy_to_onnx`. Each ONNX file embeds its weights; the matching JSON records checkpoint provenance and validation.

These graphs accept preprocessed observations (`obs`) and return raw actions (`actions`). They do not construct observation history, transform IMU measurements, scale actions, add default joint positions, or supply PD gains. Use the LEAPP bundles under `../policies/` with the ROS launcher.

The six MPM/NeRD/ROM actors concatenate `policy` (930 values) then `command` (7 values), and output 29 actions.

| Actor graph | Checkpoint | W&B status at download | Observations | Actions |
| --- | --- | --- | --- | --- |
| [g1_29dof_mpm_locomotion_5f1xyc21.onnx](g1_29dof_mpm_locomotion_5f1xyc21.onnx) | `model_39998.pt` | finished | 937 | 29 |
| [g1_29dof_rom_locomotion_tyiby5k6.onnx](g1_29dof_rom_locomotion_tyiby5k6.onnx) | `model_19999.pt` | finished | 937 | 29 |
| [g1_mpm_locomotion_8y9fhovl.onnx](g1_mpm_locomotion_8y9fhovl.onnx) | `model_44499.pt` | finished | 937 | 29 |
| [g1_mpm_locomotion_jqur5jhm.onnx](g1_mpm_locomotion_jqur5jhm.onnx) | `model_19999.pt` | finished | 937 | 29 |
| [g1_mpm_locomotion_kevrlv51.onnx](g1_mpm_locomotion_kevrlv51.onnx) | `model_39998.pt` | finished | 937 | 29 |
| [g1_nerd_locomotion_x36a2qh8.onnx](g1_nerd_locomotion_x36a2qh8.onnx) | `model_19500.pt` | running | 937 | 29 |
| [g1_rft_flat_locomotion_u4za5id6.onnx](g1_rft_flat_locomotion_u4za5id6.onnx) | `model_19999.pt` | finished | 937 | 29 |
| [g1_rigid_rough_locomotion_3qymp37c.onnx](g1_rigid_rough_locomotion_3qymp37c.onnx) | `model_19999.pt` | finished | 937 | 29 |
| [g1_rft_rough_locomotion_sfwpm6xj.onnx](g1_rft_rough_locomotion_sfwpm6xj.onnx) | `model_19999.pt` | finished | 937 | 29 |
| [g1_mpm_locomotion_aga5ovkp.onnx](g1_mpm_locomotion_aga5ovkp.onnx) | `model_16500.pt` | running | 937 | 29 |
| [g1_rft_rough_locomotion_6t0h2ud8.onnx](g1_rft_rough_locomotion_6t0h2ud8.onnx) | `model_19999.pt` | finished | 937 | 29 |
| [g1_mpm_locomotion_j0scsgdy.onnx](g1_mpm_locomotion_j0scsgdy.onnx) | `model_19999.pt` | finished | 937 | 29 |
| [g1_mpm_locomotion_nofmls54.onnx](g1_mpm_locomotion_nofmls54.onnx) | `model_19999.pt` | finished | 937 | 29 |
| [g1_mpm_locomotion_sky64.onnx](g1_mpm_locomotion_sky64.onnx) | `model_12000.pt` | running | 937 | 29 |
| [g1_nerd_locomotion_2qvrpyy8.onnx](g1_nerd_locomotion_2qvrpyy8.onnx) | `model_19999.pt` | finished | 937 | 29 |
| [g1_mpm_locomotion_sky64_slots13.onnx](g1_mpm_locomotion_sky64_slots13.onnx) | `model_10500.pt` | failed | 937 | 29 |
| [g1_mpm_locomotion_c8frywn3.onnx](g1_mpm_locomotion_c8frywn3.onnx) | `model_14000.pt` | running | 937 | 29 |

All models were checked over 100 inference steps. LEAPP raw action outputs matched native ONNX outputs; maximum difference against PyTorch was below 0.00001. `running` means the latest available checkpoint is not yet a completed training run.

The six policies archived on 2026-11-15 retain their native ONNX graphs and metadata in [archive/](archive/).

The three 2026-11-15 exports concatenate 930 policy-history values and seven current command values. History is oldest to newest within each observation term. The command heading quaternion is xyzw.
