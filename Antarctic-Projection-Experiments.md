<html><head></head><body><h1><span>Antarctic Projection Experiments</span></h1><h2><span>Overview</span></h2><p><span>This page describes the recommended experimental design for forward projections using the Antarctic ACCESS-ISSM configuration.</span></p><p><span>The aim is to quantify uncertainty in future Antarctic ice-sheet evolution arising from:</span></p><ul><li><p><span>climate forcing;</span></p></li><li><p><span>ocean-driven basal melting;</span></p></li><li><p><span>surface mass balance;</span></p></li><li><p><span>ice-shelf collapse and calving;</span></p></li><li><p><span>grounding-line dynamics;</span></p></li><li><p><span>basal sliding and ice rheology; and</span></p></li><li><p><span>glacial isostatic adjustment.</span></p></li></ul><p><span>Rather than treating an emissions scenario as a single deterministic projection, projection experiments should separate uncertainty in the external climate forcing from uncertainty in the response of the ice-sheet model.</span></p><p><span>A useful conceptual hierarchy is</span></p><pre><code><span>climate forcing
    ↓
ocean and atmosphere
    ↓
ice-shelf response
    ↓
grounding-line migration
    ↓
grounded-ice loss
    ↓
sea-level contribution</span></code></pre><p><span>The initial projection suite should therefore consist of a relatively small number of carefully designed experiments, followed by larger ensembles once the dominant sources of uncertainty have been identified.</span></p><div><hr></div><h2><span>Projection period</span></h2><p><span>Projection integrations should preferably extend to at least </span><strong><span>2300</span></strong><span>.</span></p><p><span>Recommended diagnostic years are:</span></p><ul><li><p><span>2020</span></p></li><li><p><span>2050</span></p></li><li><p><span>2100</span></p></li><li><p><span>2200</span></p></li><li><p><span>2300</span></p></li></ul><p><span>Results through 2100 remain important for comparison with standard climate projections, but multicentury simulations are particularly valuable for Antarctica because changes in grounding-line position and marine-basin geometry can continue long after the initial forcing is applied.</span></p><p><span>The reference projection interval can therefore be written as</span></p><pre><code><span>t0 → 2300</span></code></pre><p><span>where </span><code><span>t0</span></code><span> is the end of the model initialisation or historical-forcing period.</span></p><div><hr></div><h2><span>1. Control experiment</span></h2><p><span>Every projection suite should include a control simulation.</span></p><h3><code><span>CTRL</span></code></h3><p><span>The control experiment maintains approximately present-day climate forcing throughout the projection.</span></p><p><span>Possible choices include:</span></p><ul><li><p><span>repeating a recent climatological SMB field;</span></p></li><li><p><span>repeating a recent ocean thermal-forcing climatology;</span></p></li><li><p><span>maintaining the reference calving configuration; and</span></p></li><li><p><span>applying no externally imposed future climate trend.</span></p></li></ul><p><span>The control simulation is used to determine whether changes in the projected ice sheet are caused by future forcing or by residual model drift.</span></p><p><span>Important diagnostics include:</span></p><ul><li><p><span>volume above flotation;</span></p></li><li><p><span>grounding-line migration;</span></p></li><li><p><span>velocity drift;</span></p></li><li><p><span>regional mass change.</span></p></li></ul><p><span>A substantial secular trend in the control experiment should be investigated before interpreting forced projections.</span></p><div><hr></div><h2><span>2. Climate scenarios</span></h2><p><span>The initial projection suite should span low, intermediate-high, and high climate forcing.</span></p><p><span>A recommended baseline set is:</span></p>
Experiment | Climate pathway | Purpose
-- | -- | --
ctrl | Present-day forcing | Model drift
ssp126 | SSP1-2.6 | Low-forcing projection
ssp370 | SSP3-7.0 | Intermediate/high forcing
ssp585 | SSP5-8.5 | High-forcing projection

<p><span>An </span><code><span>ssp245</span></code><span> experiment may be added if a more densely sampled forcing range is required.</span></p><p><span>The objective is not simply to generate one result for each SSP. Each scenario provides the external climate framework within which additional uncertainty experiments can be performed.</span></p><div><hr></div><h2><span>3. Atmospheric forcing</span></h2><p><span>Atmospheric forcing primarily affects the ice sheet through surface mass balance.</span></p><p><span>A convenient anomaly formulation is</span></p><pre><code><span>SMB(x, y, t) = SMB0(x, y) + ΔSMBGCM(x, y, t)</span></code></pre><p><span>where:</span></p><ul><li><p><code><span>SMB0</span></code><span> is the reference Antarctic SMB field; and</span></p></li><li><p><code><span>ΔSMBGCM</span></code><span> is the climate-model anomaly relative to an appropriate historical period.</span></p></li></ul><p><span>This approach retains the spatial structure of the reference forcing while incorporating future climate trends.</span></p><div><hr></div><h2><span>4. Ocean forcing</span></h2><p><span>Ocean forcing is expected to be one of the most important sources of uncertainty in Antarctic projections.</span></p><p><span>The ocean forcing pipeline can be represented schematically as</span></p><pre><code><span>To, So
  ↓
Tf
  ↓
thermal forcing
  ↓
sub-shelf basal melt</span></code></pre><p><span>where:</span></p><ul><li><p><code><span>To</span></code><span> is ocean temperature;</span></p></li><li><p><code><span>So</span></code><span> is ocean salinity;</span></p></li><li><p><code><span>Tf</span></code><span> is the local freezing temperature; and</span></p></li><li><p><span>thermal forcing controls the parameterised basal melt response.</span></p></li></ul><p><span>For the existing Antarctic configuration, future ocean forcing should preferably be introduced as an anomaly to the established historical thermal-forcing climatology.</span></p><p><span>For example,</span></p><pre><code><span>TF(x, y, z, t) = TF0(x, y, z) + ΔTFGCM(x, y, z, t)</span></code></pre><p><span>This avoids replacing the reference ocean state directly with a potentially biased climate-model absolute field.</span></p><div><hr></div><h2><span>5. Basal-melt uncertainty</span></h2><p><span>A single ocean forcing should not necessarily correspond to a single basal-melt projection.</span></p><p><span>For important climate scenarios, particularly </span><code><span>ssp370</span></code><span> and </span><code><span>ssp585</span></code><span>, the projection suite should include uncertainty in the mapping between ocean forcing and sub-shelf melt.</span></p><p><span>A minimal set is:</span></p><pre><code><span>low melt
reference melt
high melt</span></code></pre><p><span>The uncertain parameter may represent, depending on the melt parameterisation:</span></p><ul><li><p><span>thermal-forcing coefficient;</span></p></li><li><p><span>exchange velocity;</span></p></li><li><p><span>cavity circulation efficiency;</span></p></li><li><p><span>melt sensitivity;</span></p></li><li><p><span>regional calibration coefficient; or</span></p></li><li><p><span>another parameter controlling the conversion from ocean state to melt.</span></p></li></ul><p><span>These experiments quantify uncertainty in ice-ocean coupling independently of emissions-scenario uncertainty.</span></p><div><hr></div><h2><span>6. Climate-model ensemble</span></h2><p><span>A projection should eventually use more than one climate model.</span></p><p><span>Rather than choosing models solely according to global mean temperature response, climate models should be selected according to their behaviour around Antarctica.</span></p><p><span>Useful selection criteria include:</span></p><ul><li><p><span>Circumpolar Deep Water warming;</span></p></li><li><p><span>continental-shelf warming;</span></p></li><li><p><span>changes in shelf-water temperature;</span></p></li><li><p><span>Southern Ocean stratification;</span></p></li><li><p><span>regional atmospheric warming;</span></p></li><li><p><span>snowfall response; and</span></p></li><li><p><span>temporal evolution of ocean anomalies.</span></p></li></ul><p><span>A small ensemble might contain three forcing members:</span></p><pre><code><span>weak Antarctic ocean warming
central Antarctic response
strong Antarctic ocean warming</span></code></pre><p><span>This produces an experimental structure of the form</span></p><pre><code><span>SSP × GCM × melt parameterisation</span></code></pre><p><span>A full Cartesian product is not required initially.</span></p><div><hr></div><h2><span>7. Forcing attribution experiments</span></h2><p><span>Dedicated attribution experiments are useful for determining which component of the climate forcing drives the simulated response.</span></p><h3><span>Ocean-only</span></h3><p><span>Apply transient future ocean forcing while retaining reference atmospheric forcing.</span></p><pre><code><span>TF = TF(t)
SMB = SMB0</span></code></pre><p><span>This isolates changes caused primarily by ice-shelf basal melting.</span></p><h3><span>SMB-only</span></h3><p><span>Apply transient atmospheric forcing while keeping the ocean state fixed.</span></p><pre><code><span>SMB = SMB(t)
TF = TF0</span></code></pre><p><span>This isolates the direct influence of future accumulation and surface melt.</span></p><h3><span>Combined</span></h3><p><span>The standard climate projection applies both.</span></p><pre><code><span>SMB = SMB(t)
TF = TF(t)</span></code></pre><p><span>Comparing these three experiments helps distinguish direct atmospheric effects from dynamically amplified ocean forcing.</span></p><div><hr></div><h2><span>8. Ice-shelf collapse and fracture</span></h2><p><span>Future ice-shelf loss can produce a strong dynamical response by reducing buttressing.</span></p><p><span>The reference simulations should retain the standard ice-shelf and calving treatment.</span></p><p><span>Separate sensitivity experiments can introduce climate-dependent ice-shelf collapse.</span></p><p><span>Possible triggering quantities include:</span></p><ul><li><p><span>surface melt;</span></p></li><li><p><span>hydrofracture;</span></p></li><li><p><span>firn saturation;</span></p></li><li><p><span>tensile stress;</span></p></li><li><p><span>damage; or</span></p></li><li><p><span>persistent thinning.</span></p></li></ul><p><span>Useful experiments include:</span></p><pre><code><span>ssp585_reference
ssp585_collapse</span></code></pre><p><span>The difference between these experiments quantifies the contribution of shelf loss and buttressing changes to future grounded-ice retreat.</span></p><p><span>An instantaneous shelf-removal experiment may also be useful as a stress test but should be interpreted as a sensitivity experiment rather than as a climate projection.</span></p><div><hr></div><h2><span>9. Grounding-line dynamics</span></h2><p><span>Grounding-line migration is a key diagnostic in Antarctic projections, particularly in marine basins.</span></p><p><span>The projection system should preserve the grounding-line treatment used in the validated reference configuration.</span></p><p><span>Changes in grounding-line position should be monitored together with grounding-line ice flux.</span></p><p><span>Important questions include:</span></p><ul><li><p><span>Does the grounding line retreat into deeper bed topography?</span></p></li><li><p><span>Does retreat expose a reverse bed slope?</span></p></li><li><p><span>Does retreat stabilise on a topographic high?</span></p></li><li><p><span>Does loss of shelf buttressing substantially increase grounding-line discharge?</span></p></li><li><p><span>Are grounding-line changes numerically converged with respect to mesh resolution?</span></p></li></ul><p><span>Regional grounding-line position should therefore be archived for all major projection experiments.</span></p><div><hr></div><h2><span>10. Basal sliding uncertainty</span></h2><p><span>Basal sliding introduces another potentially important source of projection uncertainty.</span></p><p><span>Possible sensitivity experiments include changes in:</span></p><ul><li><p><span>friction-law exponent;</span></p></li><li><p><span>effective-pressure dependence;</span></p></li><li><p><span>regularisation;</span></p></li><li><p><span>Coulomb-limited behaviour; and</span></p></li><li><p><span>the choice of sliding law itself.</span></p></li></ul><p><span>Changing the sliding law without recalibrating basal friction can produce a misleading comparison.</span></p><p><span>Where practical:</span></p><pre><code><span>new sliding law
    ↓
new inversion
    ↓
projection</span></code></pre><p><span>The corresponding basal-friction parameter should therefore be re-estimated for each fundamentally different sliding formulation.</span></p><div><hr></div><h2><span>11. Ice rheology</span></h2><p><span>Ice stiffness may also affect future flow acceleration.</span></p><p><span>Sensitivity tests may vary the rheological parameter or enhancement factor within physically plausible limits.</span></p><p><span>Possible experiments include:</span></p><ul><li><p><span>reference rheology;</span></p></li><li><p><span>softer ice;</span></p></li><li><p><span>stiffer ice; and</span></p></li><li><p><span>temperature-dependent evolution where thermodynamics are represented.</span></p></li></ul><p><span>Rheology experiments should be regarded primarily as process-uncertainty simulations.</span></p><div><hr></div><h2><span>12. Glacial isostatic adjustment</span></h2><p><span>Bedrock adjustment can modify grounding-line stability by altering local water depth and bed elevation.</span></p><p><span>Where an interactive GIA model is available, projections may use:</span></p><pre><code><span>bed(x, y, t) = bed0(x, y) + ΔbedGIA(x, y, t)</span></code></pre><p><span>A useful sensitivity pair is:</span></p><pre><code><span>gia_off
gia_on</span></code></pre><p><span>Additional experiments may vary mantle viscosity or lithospheric thickness if the GIA model permits.</span></p><p><span>GIA sensitivity becomes increasingly relevant for multicentury projections and regions undergoing large changes in grounded ice mass.</span></p><div><hr></div><h2><span>13. Recommended initial experiment suite</span></h2><p><span>A practical first projection campaign could contain approximately </span><strong><span>10–20 simulations</span></strong><span>.</span></p><h3><span>Core experiments</span></h3><pre><code><span>ctrl

ssp126_reference
ssp370_reference
ssp585_reference</span></code></pre><h3><span>Ocean sensitivity</span></h3><pre><code><span>ssp370_low_melt
ssp370_high_melt

ssp585_low_melt
ssp585_high_melt</span></code></pre><h3><span>Attribution</span></h3><pre><code><span>ssp370_ocean_only
ssp370_smb_only

ssp585_ocean_only
ssp585_smb_only</span></code></pre><h3><span>Dynamical uncertainty</span></h3><pre><code><span>ssp585_shelf_collapse
ssp585_gia
ssp585_sliding_sensitivity</span></code></pre><p><span>Additional GCM forcing members can then be added after the behaviour of the initial suite is understood.</span></p><div><hr></div><h2><span>14. Suggested experiment naming convention</span></h2><p><span>Projection experiments should use systematic names that encode the forcing and model configuration.</span></p><p><span>For example:</span></p><pre><code><span>&lt;scenario&gt;_&lt;gcm&gt;_&lt;melt&gt;_&lt;physics&gt;</span></code></pre><p><span>Examples:</span></p><pre><code><span>ssp370_gcm1_ref_ref
ssp370_gcm1_highmelt_ref
ssp585_gcm2_ref_collapse
ssp585_gcm2_ref_gia</span></code></pre><p><span>A more explicit metadata record should accompany every experiment.</span></p><p><span>Recommended metadata fields include:</span></p><pre><code><span>scenario:
gcm:
start_year:
end_year:

smb_forcing:
ocean_forcing:
thermal_forcing_reference_period:

melt_parameterisation:
melt_parameters:

sliding_law:
friction_inversion:

calving_model:
shelf_collapse_model:

gia_model:

mesh:
issm_version:
access_issm_version:</span></code></pre><div><hr></div><h2><span>15. Required diagnostics</span></h2><p><span>Projection analysis should not rely solely on total Antarctic mass change.</span></p><p><span>At minimum, archive the following quantities.</span></p><h3><span>Integrated quantities</span></h3><ul><li><p><span>grounded ice volume;</span></p></li><li><p><span>volume above flotation;</span></p></li><li><p><span>sea-level equivalent;</span></p></li><li><p><span>floating ice volume;</span></p></li><li><p><span>grounded area;</span></p></li><li><p><span>floating area.</span></p></li></ul><h3><span>Flux diagnostics</span></h3><p><span>Archive:</span></p><ul><li><p><span>grounding-line discharge;</span></p></li><li><p><span>calving flux;</span></p></li><li><p><span>basal melt;</span></p></li><li><p><span>surface mass balance;</span></p></li><li><p><span>total mass balance.</span></p></li></ul><p><span>A schematic mass budget is</span></p><pre><code><span>dM/dt = SMB - grounding-line discharge - calving - basal melt</span></code></pre><p><span>with the precise terms depending on whether the budget is evaluated over grounded ice, floating ice, or the entire ice-sheet domain.</span></p><div><hr></div><h2><span>16. Spatial diagnostics</span></h2><p><span>Save spatial fields frequently enough to diagnose dynamical transitions.</span></p><p><span>Important fields include:</span></p><ul><li><p><span>ice thickness;</span></p></li><li><p><span>surface elevation;</span></p></li><li><p><span>bed elevation;</span></p></li><li><p><span>velocity magnitude;</span></p></li><li><p><span>velocity components;</span></p></li><li><p><span>basal friction;</span></p></li><li><p><span>basal shear stress;</span></p></li><li><p><span>effective pressure;</span></p></li><li><p><span>grounding-line position;</span></p></li><li><p><span>floating/grounded mask;</span></p></li><li><p><span>basal melt rate;</span></p></li><li><p><span>SMB;</span></p></li><li><p><span>strain rate;</span></p></li><li><p><span>viscosity or rheological parameter; and</span></p></li><li><p><span>ice-front position.</span></p></li></ul><p><span>Annual output may be sufficient for many integrated quantities, while full high-resolution fields can be written less frequently if storage is restrictive.</span></p><div><hr></div><h2><span>17. Basin-scale analysis</span></h2><p><span>Projection results should be analysed both continent-wide and by drainage basin.</span></p><p><span>Particular attention should be given to regions including:</span></p><ul><li><p><span>Amundsen Sea Embayment;</span></p></li><li><p><span>Ross sector;</span></p></li><li><p><span>Filchner-Ronne sector;</span></p></li><li><p><span>Wilkes Land;</span></p></li><li><p><span>Aurora Subglacial Basin;</span></p></li><li><p><span>Totten Glacier region;</span></p></li><li><p><span>Pine Island Glacier; and</span></p></li><li><p><span>Thwaites Glacier.</span></p></li></ul><p><span>For each basin, useful diagnostics include:</span></p><pre><code><span>mass change
volume above flotation
grounding-line discharge
grounding-line position</span></code></pre><p><span>Regional analysis is important because compensating changes across Antarctica can obscure major dynamical transitions in individual basins.</span></p><div><hr></div><h2><span>18. Ensemble strategy</span></h2><p><span>The first objective should be to determine which uncertainties dominate the projection.</span></p><p><span>Rather than immediately running a complete Cartesian product such as</span></p><pre><code><span>NSSP
× NGCM
× Nmelt
× Nsliding
× Nrheology
× NGIA</span></code></pre><p><span>use a staged ensemble design.</span></p><h3><span>Stage 1: climate response</span></h3><p><span>Run:</span></p><pre><code><span>CTRL
SSP126
SSP370
SSP585</span></code></pre><h3><span>Stage 2: forcing uncertainty</span></h3><p><span>Vary:</span></p><ul><li><p><span>climate model;</span></p></li><li><p><span>ocean forcing;</span></p></li><li><p><span>melt response.</span></p></li></ul><h3><span>Stage 3: dynamical uncertainty</span></h3><p><span>Vary selected parameters associated with:</span></p><ul><li><p><span>sliding;</span></p></li><li><p><span>calving;</span></p></li><li><p><span>fracture;</span></p></li><li><p><span>GIA;</span></p></li><li><p><span>rheology.</span></p></li></ul><h3><span>Stage 4: parameter ensemble</span></h3><p><span>Once dominant parameters are known, construct a parameter ensemble or probabilistic ensemble focused on those processes.</span></p><p><span>This provides substantially more information per simulation than an initial brute-force Cartesian product.</span></p><div><hr></div><h2><span>19. Model configuration</span></h2><p><span>Projection experiments should branch from a common validated Antarctic initial condition.</span></p><p><span>The existing ACCESS-ISSM Antarctic configuration contains approximately:</span></p><pre><code><span>~2 million vertices
~3.9 million elements</span></code></pre><p><span>Because individual multicentury simulations at this resolution are computationally expensive, ensemble design should explicitly account for computational cost.</span></p><p><span>Initial ensemble sizes of approximately </span><strong><span>10–20 members</span></strong><span> are therefore reasonable for development and sensitivity analysis before substantially larger parameter ensembles are attempted.</span></p><p><span>All projection members should otherwise retain the same numerical settings unless the numerical parameter itself is under investigation.</span></p><div><hr></div><h2><span>20. Projection workflow</span></h2><p><span>The recommended workflow is:</span></p><pre><code><span>validated initial state
        |
        v
control integration
        |
        v
reference SSP projections
        |
        v
forcing attribution
        |
        v
ocean/melt ensemble
        |
        v
ice-dynamical sensitivities
        |
        v
identify dominant uncertainties
        |
        v
parameter ensemble / probabilistic projections</span></code></pre><p><span>Before launching a large ensemble, the control and initial scenario simulations should be inspected for:</span></p><ul><li><p><span>excessive model drift;</span></p></li><li><p><span>grounding-line numerical instability;</span></p></li><li><p><span>unrealistic ice-shelf behaviour;</span></p></li><li><p><span>anomalous velocity growth;</span></p></li><li><p><span>mass-budget closure;</span></p></li><li><p><span>forcing discontinuities at the projection start date; and</span></p></li><li><p><span>sensitivity to output or solver configuration.</span></p></li></ul><div><hr></div><h2><span>21. Minimum recommended projection set</span></h2><p><span>For an initial ACCESS-ISSM production campaign, the minimum useful set is:</span></p><pre><code><span>CTRL

SSP126 reference
SSP370 reference
SSP585 reference

SSP370 low melt
SSP370 high melt

SSP585 low melt
SSP585 high melt

SSP585 ocean-only
SSP585 SMB-only

SSP585 shelf-collapse sensitivity
SSP585 GIA sensitivity</span></code></pre><p><span>This provides a compact experiment suite while sampling:</span></p><pre><code><span>scenario uncertainty
+ ocean uncertainty
+ forcing attribution
+ ice-dynamical uncertainty</span></code></pre><p><span>and provides a clear foundation for a future Antarctic projection ensemble.</span></p></body></html>