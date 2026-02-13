# RP3 Math Notebook (Energy Resource Modelling)

README — 

This file contains first-pass models of both the completed wind branch and water branch of energy production, utilizing calculus and data that graphs measured variables; power output against time. Also, a completed toy-model analysis of a small, run-of-river hydropower system designed for the city of Tadoussac in the region of Québec. The model evaluates whether local hydro resources can meet community-scale electricity demand using realistic physical assumptions and simplified numerical models, such as numerical integrations. Specifically, the numerical integration taking place is the trapezoid rule. The trapezoid rule is a sum rule that is applied at every power output model step, and is used to find the antiderivative of power, which is energy (the derivative of energy is power). The energy values are then used to quantify the relative output that can be produced from a particular source, allowing for comparison and analysis.

Phase 1: Resource-to-Power Conversion

Phase 1 focuses on converting natural energy resources into electrical power using basic physics and mathematical integration.

Wind Power Modelling

Wind speed data is converted into electrical power using the standard wind power equation:

𝑃=1/2𝜌𝐴𝐶𝑝𝑣^3

where air density, rotor swept area, power coefficient, and wind speed are assumed constant. A rated power cap is applied to represent the maximum output of a realistic utility-scale wind turbine, which has a rotor radius of 60m. Power output is evaluated on an hourly basis, capturing short-term variability of wind conditions throughout a 25 day period. The model provides an estimated annual energy of 20,516,746 kWh.

Some assumptions when modeling was constant air density and turbine efficiency and simplified power capping instead of a full turbine power curve. The code for this branch of renewable energy source highlights the variability of wind power and illustrates its overalls energy reliability as a potential sustainable source/alternative for current energies.

Hydropower Modeling

Daily river flow data is converted into electrical power using the equation:

𝑃=𝜂𝜌𝑔𝑄𝐻

where efficiency, water density, gravity, flow rate, and hydraulic head are assumed constant. Daily power values are upsampled to an hourly resolution to allow comparison with demand and storage models. The parameters are chosen to represent a small hydropower plant suitable for the Sainte-Marguerite River near Tadoussac. The model assumes constant turbine efficiency and a fixed hydraulic head, providing an annual energy output of 64.8 GWh.  These simplifications provide a first-pass estimate of the river’s energy potential and determine whether river flow can reliably support local energy needs.

Note: It graphs seasonal variability and provides an understanding of the change in energy supply based on extraneous variables (snowmelt, precipitation) for the later phase (Water Branch for Phase 2).

Phase 2: Demand, Storage, and Dispatch - Tadoussac Hydropower

Phase 2 builds on the power output from Phase 1 and examines whether supply can meet demand.

The Toy Electricity Demand Profile is an hourly demand model that is constructed using a baseline load, daily variation, and random noise. It represents average residential + commercial electricity use in a small community rather than a full provincial grid, which is perfect for interpreting whether Tadoussac alone can rely on hydropower.

The Energy Storage and Dispatch Model is a simplified reservoir storage system that absorbs excess generation and supplies energy during deficits, ideal for situations where water flow may be inconsisent and the city still needs reliable energy. It stores this energy in an industrial-specific battery. This model includes limits on maximum stored energy, turbine charge and discharge rates. The model tracks when demand is met and calculates overall system reliability.

The numerical approaches are a discrete forward time-stepping method and a continuous ODE model solved with solve_ivp.

The results are compared to illustrate numerical differences and modelling trade-offs. The time-series plots of power generation, demand, and storage state of charge are interpretations that focus on seasonal effects, storage limitations, and if this renewable energy system is reliable.

Limitations

This model is intentionally simplified and has several important limitations:

Constant Parameters - Efficiency, hydraulic head, and turbine performance are assumed constant, whereas real systems experience losses due to wear, debris, freezing, and operational constraints.

Simplified Hydrology - River flow is treated as an external input and does not account for ice formation, extreme flooding events, or climate-driven long-term changes.

Because of these simplifications, the results should be interpreted as order-of-magnitude estimates and conceptual insights, not detailed engineering predictions.

This model is conceptual and NOT a final engineering design. It is intended to demonstrate how renewable energy systems can be modelled from first principles, the role of storage in balancing variable generation and the feasibility of micro-hydropower as a sustainable energy solution for Tadoussac.

All assumptions, parameters, and simplifications are stated and justified within the code!