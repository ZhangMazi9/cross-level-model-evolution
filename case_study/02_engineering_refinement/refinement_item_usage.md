# Refinement Item Usage in the Landing-Gear Model

MO-016 and PA-009 illustrate how engineering refinement information corresponds to objects and parameter settings in the landing-gear engineering model. Both items are classified as `Direct` in the project's expert assessment: MO-016 concerns wheel motion and tire contact, while PA-009 provides tire stiffness information.

## MO-016: Tire contact dynamics

MO-016, named `TireContactDynamics`, describes wheel-side unsprung-mass motion and tire deformation upon ground contact. It associates this behavior with parameters including unsprung mass `M_u` and tire stiffness `K_t`.

The engineering model represents this behavior through wheel rigid bodies and tire contact-force elements. The solver input identifies the following objects:

| Object type | Engineering model identifier |
| --- | --- |
| Inboard wheel rigid body | `MLG_Wheel (Left Inboard)` |
| Outboard wheel rigid body | `MLG_Wheel (Left Outboard)` |
| Inboard tire element | `Tire.MLG Left Inboard` |
| Outboard tire element | `Tire.MLG Left Outboard` |

The rigid bodies represent wheel motion, and the tire elements calculate contact forces.

MO-016 therefore corresponds to wheel rigid bodies, tire contact-force elements, and their characteristic data.

## PA-009: Tire stiffness

PA-009, named `K_t`, defines a tire stiffness approximation associated with MO-016. The refinement package specifies an initial value of **1,700,000 N/m**.

| Representation | Identifier |
| --- | --- |
| Refinement parameter | `K_t` |
| Optimization variable | `tire_stiffness` |
| Engineering script variable | `dimension2` |
| CATAnalysis parameter | `Tire Stiffness Aproximation` |

The engineering script opens the analysis model, retrieves the named CATAnalysis parameter, assigns its value, and invokes the solver.

PA-009 thus corresponds to an editable tire stiffness input suitable for parameter studies and optimization. Its engineering use connects the refinement item's meaning, unit, and value to a specific parameter field used by the solver workflow.

## Combined use

MO-016 identifies the wheel-motion and tire-contact modeling elements. PA-009 supplies a stiffness input for that part of the model. Together, they illustrate the correspondence between object definitions and engineering entities, and between parameter definitions and engineering settings.


