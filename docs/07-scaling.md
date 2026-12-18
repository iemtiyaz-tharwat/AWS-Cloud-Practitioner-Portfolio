# 07 — Scaling Methods

Scaling changes system capacity to handle workload demand.

## Vertical scaling (scale up/down)
Increase or decrease the resources of one machine, such as CPU or memory.

- Simple for some applications.
- Has an upper limit based on available instance sizes.
- May require downtime or restart depending on the system.

## Horizontal scaling (scale out/in)
Add or remove instances or nodes.

- Can improve capacity and resilience.
- Requires the application and data layer to support distributed operation.
- Often paired with load balancing and automated scaling.

## Elasticity

Elasticity is the ability to adjust capacity as demand changes. Scaling is the action; elasticity describes how flexibly capacity follows demand.
