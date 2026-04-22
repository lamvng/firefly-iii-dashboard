# Firefly III Dashboard

A Grafana dashboard for Firefly III. It includes:

1. Account summary: current balance and last activity.
2. Account balance evolution over time.
3. Spending by category.
4. Monthly spending by category.
5. Daily spending by category.
6. Transaction history.

## Prerequisites

Grafana must be installed with the Firefly PostgreSQL database configured as a data source.

## Installation

Use the `my-finance.json` file in this repository and [import the dashboard](https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/import-dashboards/) into Grafana.

## Compatibility

Tested with PostgreSQL 17 and Grafana 13.
