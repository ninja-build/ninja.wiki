spack install ninja
#THE STRUCTURE OF THE TWIN

/core
  core.js
  event-bus.js
  state.js
  registry.js
  simulation-engine.js
  time-engine.js

/twins
  patient-twin.js
  bed-twin.js
  icu-twin.js
  doctor-twin.js

/systems
  hospital-flow.js
  emergency-orchestrator.js
  resource-manager.js

/ui
  live-dashboard.js
  icu-view.js
  patient-map.js