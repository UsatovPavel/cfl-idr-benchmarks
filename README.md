# CFL-IDR benchmark inputs

Original repository — [Maxim Rodionov’s cfl-idr-with-gll](https://github.com/RodionovMaxim05/cfl-idr-with-gll).

All 30 DOT files match the [original benchmark directories](https://github.com/RodionovMaxim05/cfl-idr-with-gll/tree/09ededdc81c0e6d8e622defadcd4a4dadc4a2298/benchmark) byte for byte. The files were extracted from the [Qilin project's fork](https://github.com/UsatovPavel/cfl-idr-with-gll/tree/c0fdbe74264f2107aaa48f98307dcd3d7a316fca/benchmark).

| Directory | Graphs | Source cited by the original benchmark |
|---|---:|---|
| `graphs_unlimited` | 16 | [Java program-analysis graphs](https://github.com/verbinna22/graphs_unlimited) |
| `taint_additional` | 4 | [Android taint graphs](https://github.com/sdingcn/mutual-refinement/tree/main/exp) |
| `valueflow` | 10 | [LLVM value-flow graphs](https://github.com/sdingcn/mutual-refinement/tree/main/exp) |

See the [original dataset notes](https://github.com/RodionovMaxim05/cfl-idr-with-gll/blob/09ededdc81c0e6d8e622defadcd4a4dadc4a2298/README.md#dataset-characteristics) for label mappings and references. The accompanying LICENSE is reproduced from the source repository. Consult each upstream collection for its terms.

Run `sha256sum -c SHA256SUMS` from the repository root to verify the inputs. The benchmark scripts and the separate Go reference suite remain in [Qilin](https://github.com/UsatovPavel/Qilin/pull/17).
