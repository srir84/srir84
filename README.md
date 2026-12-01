### Hi, I'm Sri

**Principal Software Engineer (19+ years)** building **high-performance search engines, distributed systems, and production Applied AI infrastructure** in Rust, Go, C, and Python.

- **Production scale:** Architected subscriptions & entitlements platforms serving **50M+ users and 1.5B monthly visits at 99.99% reliability**, scaled real-time billing engines to **20,000 TPS** (1B+ monthly transactions), and led production **agentic AI / MCP / RAG** and **Java → Rust** migrations cutting latency by **90%**.
- **Engineering philosophy:** Verifiable systems engineering — formal specs, reproducible benchmarks, fault injection, differential reference models, and mutation-tested verification loops that keep systems fast and correct under failure.

---

### Flagship Open-Source Systems

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/srir84/vector-index-rust"><img src="https://raw.githubusercontent.com/srir84/vector-index-rust/main/diagrams/benchmark.png" alt="vindex benchmark chart" width="100%"/></a><br/>
<strong><a href="https://github.com/srir84/vector-index-rust">vindex</a></strong> · Rust, NEON SIMD, Python<br/>
<sub>Self-tuning Vamana + RoarGraph ANN index; <b>1.12×–2.08× faster</b> than ScaNN/Faiss/Glass on 9/13 VIBE datasets (<a href="https://srir84.github.io/vector-index-rust/page/results.html">live benchmarks</a> · <a href="https://github.com/srir84/vector-index-experiments">bench suite</a>).</sub>
</td>
<td width="33%" valign="top">
<a href="https://github.com/srir84/ratelimiter"><img src="https://raw.githubusercontent.com/srir84/ratelimiter/main/diagrams/README-d1-92790af1.png" alt="ratelimiter architecture" width="100%"/></a><br/>
<strong><a href="https://github.com/srir84/ratelimiter">ratelimiter</a></strong> · Go, Valkey Lua, Python<br/>
<sub>Multi-server shared token bucket with signed exact-once refunds, Python differential oracle, and fault injection; <b>21.4K decisions/s, &lt;3 ms p99</b> (<a href="https://srir84.github.io/ratelimiter/">code map</a>).</sub>
</td>
<td width="33%" valign="top">
<a href="https://github.com/srir84/gps-tile-server"><img src="https://raw.githubusercontent.com/srir84/gps-tile-server/main/docs/images/readme-world-gps.jpg" alt="gpstiles 2.7B GPS world heat map" width="100%"/></a><br/>
<strong><a href="https://github.com/srir84/gps-tile-server">gpstiles</a></strong> · C11, zlib, mmap<br/>
<sub>300 KB single-binary tile server rendering <b>2.7B GPS points</b> on demand from one Morton-sorted file; world tile <b>164 → 0.6 ms</b> (&lt;52 ms p99).</sub>
</td>
</tr>
</table>

---

[LinkedIn](https://www.linkedin.com/in/sri-r-9a1762261/) · [Email](mailto:srondla84@gmail.com)
