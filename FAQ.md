# Frequently Asked Questions
## What is the difference between `AMDGPU_TOP` and [RadeonTop](https://github.com/clbr/radeontop) ?

|    | `AMDGPU_TOP` | `RadeonTop` |
| :- | :----------: | :---------: |
| Language | Rust | C |
| translation | N | Y |
| radeon (R600) support | N | Y |
| amdgpu support | Y | Y |
| GRBM performance counter support | Y | Y |
| GFX10 GRBM performance counter support [^1] [^2] | Y | N |
| GRBM2 performance counter support | Y | N |
| CP_STAT performance counter support | Y | N |
| `fdinfo` (VRAM and GPU engines usage per process ) | Y | N |
| Sensors | Y | N |
| [GPU Metrics](https://github.com/Umio-Yasuno/amdgpu_top/wiki/Information#gpu-metrics) | Y | N |

`AMDGPU_TOP` also displays information such as the number of CUs, VRAM type, and VRAM bus width available from `libdrm_amdgpu`.

[^1]: In GFX10, GRBM indexes are different from previous generations.  
[^2]: <https://github.com/clbr/radeontop/pull/93>  