# Chapter 18: Scaling Compute, Storage, and Autoscaling

Scaling means adjusting a deployment to handle changes in workload. Atlas offers configuration options that vary by deployment type and current product capabilities. Scaling can improve capacity, but it may increase cost or change performance characteristics. Measure the workload and review the current service terms before changing production resources.

## Learning goals

- Distinguish adding capacity from fixing inefficient work.
- Understand vertical scaling, horizontal scaling, and storage growth.
- Review autoscaling behavior and cost implications.
- Plan changes with verification and rollback considerations.

## Scale after measuring

First determine what is constrained: CPU, memory, storage, connections, disk throughput, query design, network latency, or application capacity. Increasing deployment size does not fix an unbounded query or poor data model. Optimizing code does not help if the real limit is storage or a regional network path.

Vertical scaling changes resources available to a deployment. Horizontal scaling distributes data or workload across more resources, often involving sharding. Storage scaling addresses capacity. Each approach has different operational and cost implications.

## Autoscaling

Autoscaling can adjust resources in response to measured conditions within configured limits. Availability, supported metrics, minimum/maximum settings, and behavior depend on deployment type and cloud provider. Review what triggers a scale event, how quickly it applies, whether restarts or brief transitions can occur, and how billing changes.

Autoscaling should not replace alerts or cost controls. Set limits appropriate to the budget and workload, monitor scale events, and test behavior under representative load in a non-production environment first.

## Capacity planning loop

1. Record the workload and growth assumptions.
2. Measure baseline usage and latency.
3. Identify the actual bottleneck.
4. Estimate the smallest change that addresses it.
5. Review cost and availability impact.
6. Apply in a controlled window if needed.
7. Compare metrics and user-visible behavior.
8. Keep, adjust, or roll back the change based on evidence.

## Exercises

1. A query scans most documents and CPU is high. Should you immediately scale up? Why?
2. Name two different symptoms that might point to storage capacity rather than CPU.
3. What should you check before enabling autoscaling?
4. Create a simple table for baseline metric, desired threshold, and action owner.
5. Explain why a maximum autoscaling limit is useful.

### Exercise answers

1. First inspect the query plan and workload. A missing index or unnecessary scan may be the cause; scaling may add cost without fixing it.
2. Storage use nearing a configured limit, disk capacity alerts, or write failures due to insufficient space may indicate storage concerns. Confirm through current metrics and documentation.
3. Check supported deployment type, trigger behavior, min/max bounds, billing, maintenance impact, and alerting.
4. Any suitable baseline is acceptable if the metric, unit, observation window, threshold, and responsible person are clear.
5. It limits unexpected resource growth and cost; the limit should still be high enough for the service's requirements.

## Challenge: plan for traffic growth

A learning app expects traffic to increase during a course launch. Write a capacity plan with baseline metrics, load test, scaling option, cost guardrail, alert, and post-change verification. Do not use a production deployment for an uncontrolled load test.

### Challenge solution outline

Establish normal request rate, latency, resource use, storage, and connection behavior. Load test an isolated environment with representative data and an approved workload. Identify the bottleneck, choose an appropriate scale or query optimization, set a budget/maximum, configure actionable alerts, and compare the same measurements after the change. Stop the test and remove temporary resources afterward.

## Chapter checklist

- [ ] I measure the bottleneck before scaling.
- [ ] I distinguish compute, storage, and sharding changes.
- [ ] I understand autoscaling limits and cost impact.
- [ ] I verify performance and cost after a change.

## Further reading

- [Scale Atlas deployments](https://www.mongodb.com/docs/atlas/scale-cluster/)
- [Configure autoscaling](https://www.mongodb.com/docs/atlas/scale-cluster/#configure-autoscaling)
- [Atlas billing](https://www.mongodb.com/docs/atlas/billing/)
