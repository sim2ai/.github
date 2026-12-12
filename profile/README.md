# SIM2AI · Physical AI & Deterministic Industrial Digital Twin Lab

> Clean-room deterministic state-machine cores, physical-AI safety firewalls, and zero-install fault benchmarks for industrial digital twins (`Unity 6.3` / `C#`).

Most 3D industrial screens fail in production not because of rendering fidelity, but because sensor dropouts freeze stale numbers, inertial physics keeps coasting after E-Stop release, frame-rate-bound logic drifts across monitors, or shared pumps accept conflicting commands. **SIM2AI** isolates physics visualization from hard deterministic rules behind verifiable C# contracts and fault regression gates.

---

### Flagship Open-Source Core & Interactive Benchmarks

| Resource | Highlights | Link |
| :--- | :--- | :--- |
| **Unity 6.3 Clean-Room MIT Core** | 4 deterministic C# primitives (`TelemetryGuard<T>`, `EquipmentInterlock`, `SharedResourceArbiter`, `DeterministicSimClock`), `13/13` NUnit mutation CI & sanitized PortTwin telemetry | [sim2ai/unity6-industrial-twin-failsafe-core](https://github.com/sim2ai/unity6-industrial-twin-failsafe-core) |
| **Zero-Install Web Fault Sandbox** | Interactive browser reproduction of 4 deterministic field exams (Global CDN, `$0` backend) | [GitHub Pages](https://sim2ai.github.io/unity6-industrial-twin-failsafe-core/) · [Cloudflare Mirror](https://en.sim2ai.cn/demo/) |
| **Release v1.1.0 (UPM + CI)** | Pinned Unity Package Manager Git URL (`#v1.1.0`), standalone MIT UPM `.zip` & automated `.NET 8` mutation gate (`1080p` capture in `v1.0.0`) | [v1.1.0 Release](https://github.com/sim2ai/unity6-industrial-twin-failsafe-core/releases/tag/v1.1.0) |

#### Quick Install via Unity Package Manager (UPM)

```text
https://github.com/sim2ai/unity6-industrial-twin-failsafe-core.git?path=/Assets/PhysicalAILab.DeterministicTwin#v1.1.0
```

---

### Portal & Engineering Contact

- **SIM2AI Engineering Portal**: https://en.sim2ai.cn
- **Architecture Review & Inquiries**: `xian@sim2ai.cn`

> *Safety Notice: All open-source primitives and benchmarks are clean-room reference models for validation and simulation training. Real-plant physical safety interlocks must remain enforced by hardware PLCs and hardwired E-Stop circuits.*
