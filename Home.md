## Overlay version check

_Last updated: 2026-09-18T11:00:56Z (automated)_

| Status | Count | % |
| --- | --- | --- |
| ERROR: could not read source.json | 1 | 1.6% |
| ERROR: major version change | 10 | 16.1% |
| ERROR: minor version change | 6 | 9.7% |
| ERROR: patch version change | 1 | 1.6% |
| OK | 44 | 71.0% |
| NOK | 18 | 29.0% |
| Sum | 62 | 100% |

| Overlay workspace | Overlay package folder | Source backstage version | Source package name | Source package version | Status / Error |
| --- | --- | --- | --- | --- | --- |
| acr | plugins/acr | 1.54.7 | @backstage-community/plugin-acr | 1.28.0 | OK |
| adoption-insights | plugins/adoption-insights | 1.54.6 | @red-hat-developer-hub/backstage-plugin-adoption-insights | 1.0.1 | ERROR: rhdh-bsp-adoption-insights.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-adoption-insights:bs_1.52.0__0.9.1' does not end with '__1.0.1'; rhdh-bsp-adoption-insights.yaml: spec.version '0.9.1' does not match package version '1.0.1' (major version change) |
| adoption-insights | plugins/adoption-insights-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-adoption-insights-backend | 1.0.1 | ERROR: rhdh-bsp-adoption-insights-backend.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-adoption-insights-backend:bs_1.52.0__0.9.1' does not end with '__1.0.1'; rhdh-bsp-adoption-insights-backend.yaml: spec.version '0.9.1' does not match package version '1.0.1' (major version change) |
| adoption-insights | plugins/analytics-module-adoption-insights | 1.54.6 | @red-hat-developer-hub/backstage-plugin-analytics-module-adoption-insights | 1.0.1 | ERROR: rhdh-bsp-analytics-mod-adoption-insights.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-analytics-module-adoption-insights:bs_1.52.0__0.9.1' does not end with '__1.0.1'; rhdh-bsp-analytics-mod-adoption-insights.yaml: spec.version '0.9.1' does not match package version '1.0.1' (major version change) |
| ai-integrations | plugins/catalog-backend-module-model-catalog | 1.54.6 | @red-hat-developer-hub/backstage-plugin-catalog-backend-module-model-catalog | 1.1.0 | OK |
| ai-integrations | plugins/catalog-techdoc-url-reader-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-catalog-techdoc-url-reader-backend | 0.6.3 | OK |
| ai-integrations | plugins/catalog-backend-module-ai-resource-extensions | 1.54.6 | @red-hat-developer-hub/backstage-plugin-catalog-backend-module-ai-resource-extensions | 0.5.2 | OK |
| ai-integrations | plugins/catalog-backend-module-ai-resource-agent | 1.54.6 | @red-hat-developer-hub/backstage-plugin-catalog-backend-module-ai-resource-agent | 0.4.1 | OK |
| ai-integrations | plugins/catalog-backend-module-ai-model-server | 1.54.6 | @red-hat-developer-hub/backstage-plugin-catalog-backend-module-ai-model-server | 0.3.1 | OK |
| ai-integrations | plugins/kserve-kubeflow-connector-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-kserve-kubeflow-connector-backend | 0.2.0 | OK |
| analytics | plugins/analytics-module-ga4 | 1.54.5 | @backstage-community/plugin-analytics-module-ga4 | 0.22.0 | OK |
| analytics | plugins/analytics-module-matomo | 1.54.5 | @backstage-community/plugin-analytics-module-matomo | 1.31.0 | OK |
| analytics | plugins/analytics-module-newrelic-browser | 1.54.5 | @backstage-community/plugin-analytics-module-newrelic-browser | 0.22.0 | OK |
| analytics | plugins/analytics-provider-segment | 1.54.5 | @backstage-community/plugin-analytics-provider-segment | 1.31.1 | OK |
| app-defaults | plugins/app-auth | 1.54.6 | @red-hat-developer-hub/backstage-plugin-app-auth | 1.1.0 | OK |
| app-defaults | plugins/app-defaults | 1.54.6 | @red-hat-developer-hub/backstage-plugin-app-defaults | 1.3.0 | OK |
| app-defaults | plugins/app-integrations | 1.54.6 | @red-hat-developer-hub/backstage-plugin-app-integrations | 1.1.0 | OK |
| argocd | plugins/argocd | 1.54.7 | @backstage-community/plugin-argocd | 3.1.2 | ERROR: backstage-community-plugin-argocd.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/backstage-community-plugin-argocd:bs_1.49.4__2.8.0' does not end with '__3.1.2'; backstage-community-plugin-argocd.yaml: spec.version '2.8.0' does not match package version '3.1.2' (major version change) |
| argocd | plugins/argocd-backend | 1.54.7 | @backstage-community/plugin-argocd-backend | 1.7.2 | ERROR: backstage-community-plugin-argocd-backend.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/backstage-community-plugin-argocd-backend:bs_1.49.4__1.4.0' does not end with '__1.7.2'; backstage-community-plugin-argocd-backend.yaml: spec.version '1.4.0' does not match package version '1.7.2' (minor version change) |
| bulk-import | plugins/bulk-import | 1.54.6 | @red-hat-developer-hub/backstage-plugin-bulk-import | 9.1.0 | ERROR: red-hat-developer-hub-backstage-plugin-bulk-import.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-bulk-import:bs_1.54.6__9.0.1' does not end with '__9.1.0'; red-hat-developer-hub-backstage-plugin-bulk-import.yaml: spec.version '9.0.1' does not match package version '9.1.0' (minor version change) |
| bulk-import | plugins/bulk-import-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-bulk-import-backend | 9.1.0 | ERROR: red-hat-developer-hub-backstage-plugin-bulk-import-backend.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-bulk-import-backend:bs_1.54.6__9.0.1' does not end with '__9.1.0'; red-hat-developer-hub-backstage-plugin-bulk-import-backend.yaml: spec.version '9.0.1' does not match package version '9.1.0' (minor version change) |
| extensions | plugins/catalog-backend-module-extensions | 1.54.6 | @red-hat-developer-hub/backstage-plugin-catalog-backend-module-extensions | 1.0.0 | ERROR: rhdh-bsp-ctlg-backend-mod-extensions.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-catalog-backend-module-extensions:bs_1.54.6__0.20.0' does not end with '__1.0.0'; rhdh-bsp-ctlg-backend-mod-extensions.yaml: spec.version '0.20.0' does not match package version '1.0.0' (major version change) |
| extensions | plugins/extensions | 1.54.6 | @red-hat-developer-hub/backstage-plugin-extensions | 1.0.0 | ERROR: rhdh-bsp-extensions.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-extensions:bs_1.54.6__0.20.0' does not end with '__1.0.0'; rhdh-bsp-extensions.yaml: spec.version '0.20.0' does not match package version '1.0.0' (major version change) |
| extensions | plugins/extensions-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-extensions-backend | 1.0.0 | ERROR: rhdh-bsp-extensions-backend.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-extensions-backend:bs_1.54.6__0.20.0' does not end with '__1.0.0'; rhdh-bsp-extensions-backend.yaml: spec.version '0.20.0' does not match package version '1.0.0' (major version change) |
| global-header | plugins/global-header | 1.54.6 | @red-hat-developer-hub/backstage-plugin-global-header | 3.0.0 | ERROR: red-hat-developer-hub-backstage-plugin-global-header.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-global-header:bs_1.54.6__2.0.1' does not end with '__3.0.0'; red-hat-developer-hub-backstage-plugin-global-header.yaml: spec.version '2.0.1' does not match package version '3.0.0' (major version change) |
| homepage | plugins/homepage | 1.54.6 | @red-hat-developer-hub/backstage-plugin-homepage | 2.0.0 | ERROR: red-hat-developer-hub-backstage-plugin-homepage.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-homepage:bs_1.54.6__1.18.0' does not end with '__2.0.0'; red-hat-developer-hub-backstage-plugin-homepage.yaml: spec.version '1.18.0' does not match package version '2.0.0' (major version change) |
| homepage | plugins/homepage-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-homepage-backend | 0.6.0 | ERROR: red-hat-developer-hub-backstage-plugin-homepage-backend.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-homepage-backend:bs_1.54.6__0.5.0' does not end with '__0.6.0'; red-hat-developer-hub-backstage-plugin-homepage-backend.yaml: spec.version '0.5.0' does not match package version '0.6.0' (minor version change) |
| intelligent-assistant | plugins/intelligent-assistant | 1.54.6 | @red-hat-developer-hub/backstage-plugin-intelligent-assistant | 5.2.0 | ERROR: rhdh-bsp-intelligent-assistant.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-intelligent-assistant:bs_1.54.6__5.1.0!red-hat-developer-hub-backstage-plugin-intelligent-assistant' does not end with '__5.2.0'; rhdh-bsp-intelligent-assistant.yaml: spec.version '5.1.0' does not match package version '5.2.0' (minor version change) |
| intelligent-assistant | plugins/intelligent-assistant-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-intelligent-assistant-backend | 5.2.0 | ERROR: rhdh-bsp-intelligent-assistant-backend.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-intelligent-assistant-backend:bs_1.54.6__5.1.0!red-hat-developer-hub-backstage-plugin-intelligent-assistant-backend' does not end with '__5.2.0'; rhdh-bsp-intelligent-assistant-backend.yaml: spec.version '5.1.0' does not match package version '5.2.0' (minor version change) |
| jfrog-artifactory | plugins/jfrog-artifactory | 1.54.7 | @backstage-community/plugin-jfrog-artifactory | 2.0.1 | OK |
| multi-source-security-viewer | plugins/multi-source-security-viewer | 1.54.5 | @backstage-community/plugin-multi-source-security-viewer | 1.0.2 | OK |
| multi-source-security-viewer | plugins/multi-source-security-viewer-backend | 1.54.5 | @backstage-community/plugin-multi-source-security-viewer-backend | 0.7.0 | OK |
| nexus-repository-manager | plugins/nexus-repository-manager | 1.54.7 | @backstage-community/plugin-nexus-repository-manager | 1.27.2 | OK |
| ocm |  |  |  |  | ERROR: could not read .clones/overlay/workspaces/ocm/source.json: ENOENT: no such file or directory, open '.clones/overlay/workspaces/ocm/source.json' |
| orchestrator | plugins/orchestrator | 1.54.6 | @red-hat-developer-hub/backstage-plugin-orchestrator | 6.2.1 | OK |
| orchestrator | plugins/orchestrator-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-orchestrator-backend | 8.13.1 | OK |
| orchestrator | plugins/orchestrator-backend-module-loki | 1.54.6 | @red-hat-developer-hub/backstage-plugin-orchestrator-backend-module-loki | 1.5.1 | OK |
| orchestrator | plugins/orchestrator-form-widgets | 1.54.6 | @red-hat-developer-hub/backstage-plugin-orchestrator-form-widgets | 2.2.0 | OK |
| orchestrator | plugins/scaffolder-backend-module-orchestrator | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scaffolder-backend-module-orchestrator | 1.8.1 | OK |
| quay | plugins/quay | 1.54.7 | @backstage-community/plugin-quay | 1.38.1 | OK |
| quay | plugins/quay-actions | 1.54.7 | @backstage-community/plugin-scaffolder-backend-module-quay | 2.22.1 | OK |
| quay | plugins/quay-backend | 1.54.7 | @backstage-community/plugin-quay-backend | 1.18.1 | OK |
| quickstart | plugins/quickstart | 1.54.6 | @red-hat-developer-hub/backstage-plugin-quickstart | 2.1.0 | OK |
| rbac | plugins/rbac | 1.54.7 | @backstage-community/plugin-rbac | 2.3.1 | OK |
| scorecard | plugins/scorecard | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard | 4.3.1 | OK |
| scorecard | plugins/scorecard-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend | 4.3.1 | OK |
| scorecard | plugins/scorecard-backend-module-github | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-github | 4.3.1 | OK |
| scorecard | plugins/scorecard-backend-module-jira | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-jira | 4.3.1 | OK |
| scorecard | plugins/scorecard-backend-module-openssf | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-openssf | 1.1.1 | OK |
| scorecard | plugins/scorecard-backend-module-dependabot | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-dependabot | 1.1.1 | OK |
| scorecard | plugins/scorecard-backend-module-filecheck | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-filecheck | 1.1.1 | OK |
| scorecard | plugins/scorecard-backend-module-sonarqube | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-sonarqube | 4.3.1 | OK |
| scorecard | plugins/scorecard-backend-module-catalog | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-catalog | 0.1.1 | OK |
| scorecard | plugins/scorecard-backend-module-code-coverage | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-code-coverage | 0.1.1 | OK |
| scorecard | plugins/scorecard-backend-module-dora | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-dora | 0.1.1 | OK |
| servicenow | plugins/servicenow | 1.54.7 | @backstage-community/plugin-servicenow | 1.15.2 | OK |
| servicenow | plugins/servicenow-backend | 1.54.7 | @backstage-community/plugin-servicenow-backend | 1.14.1 | OK |
| tekton | plugins/tekton | 1.54.7 | @backstage-community/plugin-tekton | 4.0.2 | OK |
| theme | plugins/theme | 1.54.6 | @red-hat-developer-hub/backstage-plugin-theme | 1.2.2 | ERROR: red-hat-developer-hub-backstage-plugin-theme.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-theme:bs_1.54.6__1.2.1' does not end with '__1.2.2'; red-hat-developer-hub-backstage-plugin-theme.yaml: spec.version '1.2.1' does not match package version '1.2.2' (patch version change) |
| theme | plugins/qe-theme | 1.54.6 | @red-hat-developer-hub/backstage-plugin-qe-theme | 0.12.0 | OK |
| topology | plugins/topology | 1.54.7 | @backstage-community/plugin-topology | 3.0.1 | ERROR: backstage-community-plugin-topology.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/backstage-community-plugin-topology:bs_1.52.0__2.16.0' does not end with '__3.0.1'; backstage-community-plugin-topology.yaml: spec.version '2.16.0' does not match package version '3.0.1' (major version change) |
| translations | plugins/translations | 1.54.6 | @red-hat-developer-hub/backstage-plugin-translations | 0.5.0 | OK |
