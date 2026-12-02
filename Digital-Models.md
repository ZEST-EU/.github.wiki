The digital models are delivered as one containerised service that the data management platform can call and subscribe to. This page describes how the service is built, how it connects to the rest of the platform and what its estimates can be used for. ZEST deliverable D3.3, section 7, gives the full account.

<img width="900" alt="The model service, its configuration and data, and its connections to the ZEST platform" src="https://raw.githubusercontent.com/wiki/ZEST-EU/.github/images/digital-models-service.png" />

1. **Model components**
    1. Mechanistic modelling component: the mass-balance model and the four soft sensors, served by the `zest-model-service` container described below.
    2. Data-driven modelling component: evaluated in D3.3 and not yet part of the container.
    3. Hybrid modelling component: evaluated in D3.3 and not carried forward, because it did not beat the data-driven estimator.
    4. Interfaces/APIs: a REST interface and NGSI-LD publication to the Orion-LD context broker, described below.
2. **Service**
    1. A Python application (FastAPI) behind a REST interface, packaged as a Docker container that runs as a non-root user and is configured entirely through environment variables.
    2. Three capabilities, each with its own endpoint: the current estimate, scenario simulation, and a forecast for the run in progress.
    3. Bearer-token authentication on every endpoint except the health check.
    4. Errors carry a stable machine-readable code and a message that names the remedy.
    5. The running service documents every endpoint at `/docs` and serves the schema at `/openapi.json`.
3. **Endpoints**

    | Endpoint | Purpose |
    |---|---|
    | `GET /model/state` | Current estimate: biomass with its band, substrate, dissolved oxygen, growth rate |
    | `GET /model/trajectory` | The full integrated trajectory |
    | `GET /model/forecast` | Forecast of the rest of the run, with the last measurement held flat as a baseline |
    | `POST /model/simulate` | Scenario analysis under conditions the user specifies |
    | `GET /model/soft_sensors` | OUR, CER, RQ and kLa |
    | `POST /model/retrain` | Retraining hook; validates its input and reports that fitting is not available in the container |
    | `GET /health`, `GET /status` | Liveness, and what the deployment serves and what its numbers mean |
    | `GET /runs`, `GET /profiles` | The loaded runs and the available reactor profiles |
    | `POST /token` | Issue a bearer token |

    `GET /model/state` and `GET /model/soft_sensors` also return NGSI-LD with `?format=ngsi-ld`.
4. **Reactor profiles**
    1. A profile holds the parameter set, the initial states, the expected channels and the uncertainty band for one reactor family. Profiles are mounted from configuration.
    2. The repository ships one profile, for the synthetic reference run. Parameter sets fitted to consortium experiments derive from partner data and are not included.
5. **Using an estimate**
    1. Fitted against dissolved oxygen, the biomass level of the mass-balance model is weakly identified: very different biomass trajectories reproduce the oxygen trace about equally well. A good oxygen fit is therefore no evidence of an accurate biomass estimate.
    2. Every estimate carries an uncertainty band (the measured hold-out error of the model family, widened outside the fitted range), a flag saying whether the inputs are inside the range the parameters were fitted in, and the provenance of the parameter set. A display that drops them presents a number the model does not support.
    3. Past the last laboratory measurement nothing constrains the estimate, and the response says how far past it the estimate is.
    4. The forecast has not been shown to beat holding the last measurement flat, so that baseline is published with every forecast. A forecast is refused when the run's laboratory samples include one flagged as unrepresentative, or when its dissolved-oxygen channel is rejected.
    5. Each run's dissolved-oxygen channel is checked when it is loaded, for readings above saturation, a channel railed at the bottom, a reading that drifts upward through the run, and a vessel so over-aerated that the culture never moves the reading. A rejected channel is reported with every estimate derived from it.
    6. kLa obtained from the oxygen balance is a calibration constant of that balance. A dissolved-oxygen step test measures the physical coefficient.
6. **Interfaces with the platform**
    1. Model output is published to the Orion-LD context broker in NGSI-LD, as a `BiomassEstimate` entity and a `SoftSensorMeasurement` entity.
    2. `BiomassEstimate` carries the biomass concentration with its band, the fitted-range flag, the hours past the last laboratory measurement, the substrate, volume, dissolved oxygen and growth rate, the reactor profile, the provenance and the model version. Units follow UN/CEFACT codes where one exists.
    3. `SoftSensorMeasurement` carries OUR, CER, the molar RQ and kLa. A quantity that could not be computed is left out of the entity, never sent as zero.
    4. The same output is also projected onto `DeviceMeasurement` entities, following the connectors' naming rule, so that the web dashboard charts it beside the reactor's own measurements and QuantumLeap stores its history. The band becomes two series, lower and upper, so it reaches the chart.
    5. The entity type names, attribute names, tenant and context address are configuration, so they can follow the platform's data model without a change to the code.
7. **Verification**
    1. The repository ships a synthetic reference run generated from the model itself, so the service, its tests and the end-to-end platform path run without experimental data. Because the same model generates and fits it, it shows that the service works, not that the model is accurate.
    2. The repository README lists the release checks and their commands: the test suite, the container check, the NGSI-LD round trip against a live broker and the end-to-end platform path.
