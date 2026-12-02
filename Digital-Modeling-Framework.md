The Digital Modelling Framework is the functional group of the ZEST digital platform that turns the signals a bioreactor already logs into estimates of quantities that cannot be measured online, such as biomass. It combines mechanistic and data-driven modelling, and its first version is reported in ZEST deliverable D3.3.

1. **Main functionalities**
    1. Soft sensors. The oxygen uptake rate (OUR), the carbon dioxide evolution rate (CER), the respiratory quotient (RQ) and the volumetric oxygen transfer coefficient (kLa) are computed continuously from the gas and liquid measurements. A value the instrument cannot resolve is withheld, never reported as zero.
    2. Mechanistic modelling. Coupled mass balances on biomass, substrate and volume, with dissolved oxygen treated as quasi-steady. The model gives the current state, scenario simulation and a forecast for the run in progress.
    3. Data-driven modelling. Gradient-boosted trees on scale-free features of the logged signals. Inside the range it was trained on, it gives the better point estimate of biomass.
    4. Hybrid modelling. A hybrid of the two, the mass-balance trajectory plus a machine-learned residual, was evaluated for the first version and did not beat the data-driven estimator under a strict leave-one-run-out test, so it is not carried forward.
    5. Uncertainty and provenance. Every estimate is published with an uncertainty band, a flag saying whether the inputs are inside the range the model was fitted in, and a statement of which parameter set produced it.
2. **Inputs and Outputs**
    1. Inputs: online process measurements (dissolved oxygen, temperature, agitation, inlet gas flows, exhaust-gas composition where available, and the cumulative liquid additions). Laboratory biomass measurements are used for fitting and for scoring.
    2. Outputs: the biomass estimate with its band, the substrate and volume states, the four soft sensors, a simulated trajectory for conditions the user specifies, and a forecast for the run in progress. Process recommendations and supervisory control build on these outputs in the [AI Decision Making and Control](https://github.com/ZEST-EU/.github/wiki/AI-Decision-Making-and-Control) group.
3. **High-Level Diagram**
<img width="900" alt="Inputs, models and outputs of the digital modelling framework" src="https://raw.githubusercontent.com/wiki/ZEST-EU/.github/images/digital-modelling-framework.png" />

*Solid boxes are delivered in the first version; dashed boxes are evaluated or under development.*

4. **Where to find it**
    1. The soft sensors and the mechanistic model are served by the `zest-model-service` repository, described on the [Digital Models](https://github.com/ZEST-EU/.github/wiki/Digital-Models) page. Its README covers running, testing and deploying it.
    2. The data-driven estimator and the evaluation of all three approaches are reported in D3.3, section 6.
