# SolarTherm v1.0

A lightweight, open-source solar water heater performance calculator for mechanical engineering students, renewable-energy learners, and experimental collector analysis.

## Run locally

Download `index.html` and open it in a modern browser. No installation, account, server, or external JavaScript dependencies are required.

## Features

- Estimate daily hot-water demand, useful solar heat, solar fraction, and remaining backup heat.
- Estimate backup electricity and illustrative electricity savings using user-supplied tariff and heater efficiency.
- Analyse measured flow rate, inlet/outlet temperatures, irradiance, and collector area to estimate useful heat rate and instantaneous thermal efficiency.
- Export results in CSV format.

## Model and limitations

The calculator uses water density of approximately 1 kg/L and specific heat capacity of 4.18 kJ/(kg·K). It is an educational first-order model, not CFD software, a certified collector rating, or a professional system-sizing recommendation. The daily model uses irradiation in kWh/m²/day; the experimental mode uses irradiance in W/m². It does not model hourly dynamics, tank stratification, pump energy, freeze protection, or scald protection.

## License

MIT. See `LICENSE`.

## Status

Early-stage project; published source and demo. No verified adoption or download metrics are claimed.
