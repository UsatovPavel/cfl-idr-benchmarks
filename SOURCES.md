# CFL-IDR benchmark inputs

This snapshot contains the 30 DOT files from [cfl-idr-with-gll at c0fdbe7](https://github.com/UsatovPavel/cfl-idr-with-gll/tree/c0fdbe74264f2107aaa48f98307dcd3d7a316fca/benchmark). Paths and file contents within each collection are unchanged.

| Directory | Graphs | Source cited by the original benchmark |
|---|---:|---|
| `graphs_unlimited` | 16 | [Java program-analysis graphs](https://github.com/verbinna22/graphs_unlimited) |
| `taint_additional` | 4 | [Android taint graphs](https://github.com/sdingcn/mutual-refinement/tree/main/exp) |
| `valueflow` | 10 | [LLVM value-flow graphs](https://github.com/sdingcn/mutual-refinement/tree/main/exp) |

See the [original dataset notes](https://github.com/UsatovPavel/cfl-idr-with-gll/blob/c0fdbe74264f2107aaa48f98307dcd3d7a316fca/README.md#dataset-characteristics) for label mappings and references. The accompanying LICENSE is reproduced from the source repository. Consult each upstream collection for its terms.

Run `sha256sum -c SHA256SUMS` from the repository root to verify the inputs. The benchmark scripts and the separate Go reference suite remain in [Qilin](https://github.com/UsatovPavel/Qilin/pull/17).
