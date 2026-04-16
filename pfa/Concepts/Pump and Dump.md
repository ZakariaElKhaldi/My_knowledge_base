---
aliases: [Market Manipulation, Crypto Frauds]
tags: [concept, finance, manipulation]
---

# Pump and Dump

## Overview
A **Pump and Dump** is a form of securities fraud that involves artificially inflating the price of an owned asset through false and misleading positive statements (the "pump"). Once the operators sell their cheaply purchased stock at the inflated price (the "dump"), the price collapses and retail investors lose their money. 

In the modern era, these schemes have heavily migrated from standard equity boiler-rooms to decentralized cryptocurrency markets, coordinated rapidly over Discord or Telegram. Furthermore, organic grassroots versions called "Crowd Pumps" (like the GameStop short squeeze) utilize similar mechanics but lacking centralized leadership.

## Mathematical Detection Models

Because standard volume-weighted moving averages act too slowly to detect a modern crypto pump (which can peak and crash within 5 minutes), researchers have developed real-time statistical anomaly detection using high-frequency data structures.

### The "Rush Order" Methodology
Orders placed by a bot or coordinated swarm are often executed in fragments at the exact same millisecond by the exchange's matching engine. 

By grouping all market volume occurring at the identical millisecond into a single block $V_k$ known as a **Rush Order**, algorithms can detect unnatural purchasing velocity. 
The core mathematical identifier metric is the moving standard deviation of these rush orders within a temporal sliding window $W$:
$$\sigma_{rush} = \sqrt{\frac{1}{W} \sum_{k=1}^{W} (V_k - \mu_{rush})^2}$$
Where $V_k$ is the set volume and $\mu_{rush}$ is the moving average of rush orders. By passing $\sigma_{rush}$ directly into the root nodes of Random Forest classifiers, researchers successfully flag anomalies instantaneously. 

## Related References
- [[The Doge of Wall Street (La Morgia 2023)]]: The seminal paper proving that tracking the $\sigma_{rush}$ equation within high-frequency chunks can detect a pump scheme within 25 seconds of its inception.
- While organic [[Social Media Sentiment]] can be used to predict normal market volatility, "Pump and Dump" schemes represent *weaponized* or *artificial* sentiment specifically designed to break standard predictive metrics.
