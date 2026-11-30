### Hi, I'm Sri

Principal Software Engineer building **high-performance search engines, distributed systems, and reliable Applied AI infrastructure** in Rust, Go, C, and Python.

My focus is **verifiable systems engineering**: clear specifications, honest reproducible benchmarks, fault injection, differential reference models, and mutation-tested verification loops that keep systems fast and correct under failure.

---

### Selected Projects

| Project | Focus | Stack | Highlight |
|---|---|---|---|
| **[vindex (`vector-index-rust`)](https://github.com/srir84/vector-index-rust)** | Vector Search Engine | Rust, ARM NEON SIMD, Python (PyO3) | Self-tuning Vamana + RoarGraph index with accuracy-targeted early stopping; 1.12×–2.08× faster than ScaNN, Faiss, Glass, and RoarGraph on 9/13 public VIBE datasets ([live benchmarks](https://srir84.github.io/vector-index-rust/page/results.html)) |
| **[gpstiles (`gps-tile-server`)](https://github.com/srir84/gps-tile-server)** | Geospatial Tile Engine | C11, zlib, `mmap` | 300 KB single-binary tile server rendering 2.7B GPS points on demand (<52 ms p99) via Morton Z-order external merge sort and implicit quadtree subdivision |
| **[ratelimiter](https://github.com/srir84/ratelimiter)** | Distributed Rate Limiting | Go, Valkey/Redis Lua, Python | Multi-server shared token bucket with store-side clocks, signed exact-once failure refunds, independent Python reference model, and fault-injection harness (21.4k decisions/s, <3 ms p99; [interactive code map](https://srir84.github.io/ratelimiter/)) |
| **[vector-index-experiments](https://github.com/srir84/vector-index-experiments)** | ANN Benchmark Suite | Python, Docker | Reproducible benchmark harness & raw results across 9 vector indexes and 13 VIBE datasets backing `vindex` |

---

<!-- Replace with your real LinkedIn & email before pushing to github.com/srir84/srir84 -->
[LinkedIn](https://www.linkedin.com/in/sri-r-9a1762261/) · [Email](mailto:srondla84@gmail.com)
