# Coverage report

## Gate 1 discovery

| Measure | Observed / denominator | Interpretation |
|---|---:|---|
| Path classification | 1,685 / 1,685 HEAD files | Unique paths compared against Git. Each has one primary class. |
| Configuration pattern scan | 748 / 1,685 | Text scan of source, tests, config and infrastructure for environment references. |
| Application source cited in feature table | 15 / 394 | Conservative measure of direct evidence. A sixteenth cited file is a story. No full semantic review claimed. |
| App entry surfaces | 6 / 6 direct apps children | Includes Storybook. Auxiliary processes are listed separately. |
| Routes | 10 / 10 identified gateway paths | Path count groups HTTP methods. Conditional registration matters. |
| Atlas gRPC declarations | 17 / 17 mapped to handler declarations | Placeholder Ping outside Atlas excluded. No RPC execution. |
| Initial domain mapping | 4 / 4 business candidates and 3 / 3 supporting groups | Each has evidence in the feature table. Unknown total business scope. |
| Feature evidence | 15 / 15 sampled observations | 18 citations, checked for path and line bounds. Does not measure all features. |

Classification uses path and suffix rules. Primary counts are application source 394, configuration 94, infrastructure 60, test 200, documentation 776, generated 155, third-party 1 and unknown 5. Test includes fixture infrastructure and stories. Generated includes 153 workflow markers and two dependency locks. Documentation includes 64 PNGs excluded from content inspection. Third-party covers the pstack license notice. Unknown covers empty path markers. No file was assigned potentially obsolete as its primary class. Review proto/placeholder/v1/ping.proto for possible retirement only after checking consumers.

Dependency trees, build outputs and caches outside HEAD are excluded. Data entities, accepted requirements, test mapping and end-to-end execution have no validated denominator yet. No coverage percentage is assigned to those dimensions. The Storybook onboarding smoke check does not validate business flows.

## Gate 2 coverage at a5450f3

| Measure | Observed / denominator | Meaning |
|---|---:|---|
| Source structure | 394 / 394 classified application files | Scanned for dependency, export, async, error and event markers. See [source coverage](source-coverage.csv). |
| Source cited directly by requirements | 39 / 394 | Remaining 355 have no direct feature evidence link. Some are referenced by architecture or inventory documents. Full semantic coverage is unknown. |
| Primary entry points | 6 / 6 application roots | Admin → ACCESS, gateway → WIRE/AUTH, Auth → AUTH, flag/config → FLAGS/TENANT, docs → DOCS, Storybook → UI. CLI → TENANT-003. Scripts, workers and certificate tooling are operational, enumerated separately. |
| Business and supporting domains | 4 / 4 and 3 / 3 | All approved groups have a domain spec. |
| Formal feature documentation | 15 / 15 Gate 1 observations plus 12 further features | 27 scoped features. No denominator for every possible library behavior. |
| API documentation | 12 / 12 gateway methods, 17 / 17 hosted RPCs, 1 / 1 separate Auth health mapping | Ping remains unhosted in the inspected registrations. Implicit framework behavior excluded. |
| Data model | 15 / 15 production Entity declarations | 12 platform and 3 tenant. Session caches, Redis and browser state treated separately. |
| Static evidence | 27 / 27 records | 61 source citations with checked file and line bounds. One citation can contain multiple spans. |
| Static test associations | 27 / 27 records | 30 links, 21 distinct files. Runtime execution in this pass 0 / 27. |

The [library census](../discovery/library-surfaces.md) covers 28 component families, 12 Vue and seven utility package entries at inventory depth. No claim of exhaustive feature or branch coverage is made.
