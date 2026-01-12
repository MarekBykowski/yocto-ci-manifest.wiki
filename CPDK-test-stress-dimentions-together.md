# CPDK Test Stress Summary (Consolidated)

| Test | Thread Stress | Memory Footprint Stress | Cache Pressure Stress | Atomic / Sync Stress | Address Coverage Stress | CXL Fabric Stress | Failure Exposure |
|------|---------------|-------------------------|-----------------------|----------------------|-------------------------|------------------|------------------|
| HelloContinent | Very Low | Very Low | Very Low | None | Very Low | Very Low | Very Low |
| HelloHemisphere | Low | Low | Low | Very Low | Low | Low | Low |
| HelloWorld | High | Medium | High | Medium | Medium | High | High |
| HelloMoon | High | Medium–High | High | Medium–High | Medium | High | High |
| HelloMars | Very High | Very High | Very High | Low | Very High | Very High | Very High |
| HelloSaturn | Extreme | Extreme | Extreme | Extreme | High | Extreme | Extreme |
| HelloGalaxy | Maximum | Maximum | Maximum | Maximum | Maximum | Maximum | Maximum |

## Stress Level Legend
- **None** – No meaningful stress
- **Very Low** – Sanity / bring-up level
- **Low** – Light validation
- **Medium** – Realistic system behavior
- **High** – Sustained system pressure
- **Very High** – Scalability limits
- **Extreme** – Worst-case contention
- **Maximum** – Full-system saturation
