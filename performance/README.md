# JMeter investigation — pending

Use Apache JMeter against **your own** running application, not a third-party service.
Start with 10 threads, 10-second ramp-up, 20 iterations, GET
`/api/blindspot/coverage?topic=litter&days=30`. Assert HTTP 200 and FeatureCollection.
For live mode configure a valid session without committing tokens or credentials.

Save .jmx, .jtl, summary and screenshots here. Record environment, dataset size, sample count,
failures, median/p95 latency and throughput. Compare at least two loads.
Inherited Artillery results are upstream evidence, not measurements of Elif's contribution.

No JMeter experiment has been run for this implementation yet.
