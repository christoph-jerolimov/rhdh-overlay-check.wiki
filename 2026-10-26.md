## Overlay version check

_Last updated: 2026-10-26T12:43:16Z (automated)_

| Status | Count | % |
| --- | --- | --- |
| ERROR: could not read source.json | 1 | 1.6% |
| ERROR: minor version change | 1 | 1.6% |
| ERROR: patch version change | 6 | 9.5% |
| OK | 55 | 87.3% |
| NOK | 8 | 12.7% |
| Sum | 63 | 100% |

| Overlay workspace | Overlay package folder | Source backstage version | Source package name | Source package version | Status / Error |
| --- | --- | --- | --- | --- | --- |
| acr | plugins/acr | 1.54.7 | @backstage-community/plugin-acr | 1.28.1 | OK |
| adoption-insights | plugins/adoption-insights | 1.54.6 | @red-hat-developer-hub/backstage-plugin-adoption-insights | 1.0.4 | OK |
| adoption-insights | plugins/adoption-insights-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-adoption-insights-backend | 1.0.4 | OK |
| adoption-insights | plugins/analytics-module-adoption-insights | 1.54.6 | @red-hat-developer-hub/backstage-plugin-analytics-module-adoption-insights | 1.0.4 | OK |
| ai-integrations | plugins/catalog-backend-module-model-catalog | 1.54.6 | @red-hat-developer-hub/backstage-plugin-catalog-backend-module-model-catalog | 1.1.0 | OK |
| ai-integrations | plugins/catalog-techdoc-url-reader-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-catalog-techdoc-url-reader-backend | 0.7.0 | ERROR: rhdh-bs-plugin-catalog-techdoc-url-reader-backend.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-catalog-techdoc-url-reader-backend:bs_1.54.9__0.6.3' does not end with '__0.7.0'; rhdh-bs-plugin-catalog-techdoc-url-reader-backend.yaml: spec.version '0.6.3' does not match package version '0.7.0' (minor version change) |
| ai-integrations | plugins/catalog-backend-module-ai-resource-extensions | 1.54.6 | @red-hat-developer-hub/backstage-plugin-catalog-backend-module-ai-resource-extensions | 0.5.2 | OK |
| ai-integrations | plugins/catalog-backend-module-ai-resource-agent | 1.54.6 | @red-hat-developer-hub/backstage-plugin-catalog-backend-module-ai-resource-agent | 0.4.1 | OK |
| ai-integrations | plugins/catalog-backend-module-ai-model-server | 1.54.6 | @red-hat-developer-hub/backstage-plugin-catalog-backend-module-ai-model-server | 0.3.1 | OK |
| ai-integrations | plugins/kserve-kubeflow-connector-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-kserve-kubeflow-connector-backend | 0.3.0 | OK |
| ai-integrations | plugins/catalog-backend-module-mcp-registry-provider | 1.54.6 | @red-hat-developer-hub/backstage-plugin-catalog-backend-module-mcp-registry-provider | 0.2.1 | OK |
| analytics | plugins/analytics-module-ga4 | 1.54.5 | @backstage-community/plugin-analytics-module-ga4 | 0.22.1 | OK |
| analytics | plugins/analytics-module-matomo | 1.54.5 | @backstage-community/plugin-analytics-module-matomo | 1.31.1 | OK |
| analytics | plugins/analytics-module-newrelic-browser | 1.54.5 | @backstage-community/plugin-analytics-module-newrelic-browser | 0.22.1 | OK |
| analytics | plugins/analytics-provider-segment | 1.54.5 | @backstage-community/plugin-analytics-provider-segment | 2.0.0 | OK |
| app-defaults | plugins/app-auth | 1.54.6 | @red-hat-developer-hub/backstage-plugin-app-auth | 1.2.0 | OK |
| app-defaults | plugins/app-defaults | 1.54.6 | @red-hat-developer-hub/backstage-plugin-app-defaults | 1.12.1 | OK |
| app-defaults | plugins/app-integrations | 1.54.6 | @red-hat-developer-hub/backstage-plugin-app-integrations | 1.1.1 | OK |
| argocd | plugins/argocd | 1.54.7 | @backstage-community/plugin-argocd | 3.1.3 | OK |
| argocd | plugins/argocd-backend | 1.54.7 | @backstage-community/plugin-argocd-backend | 1.7.2 | OK |
| bulk-import | plugins/bulk-import | 1.54.6 | @red-hat-developer-hub/backstage-plugin-bulk-import | 9.1.2 | ERROR: red-hat-developer-hub-backstage-plugin-bulk-import.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-bulk-import:bs_1.54.9__9.1.1' does not end with '__9.1.2'; red-hat-developer-hub-backstage-plugin-bulk-import.yaml: spec.version '9.1.1' does not match package version '9.1.2' (patch version change) |
| bulk-import | plugins/bulk-import-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-bulk-import-backend | 9.1.2 | ERROR: red-hat-developer-hub-backstage-plugin-bulk-import-backend.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-bulk-import-backend:bs_1.54.9__9.1.1' does not end with '__9.1.2'; red-hat-developer-hub-backstage-plugin-bulk-import-backend.yaml: spec.version '9.1.1' does not match package version '9.1.2' (patch version change) |
| extensions | plugins/catalog-backend-module-extensions | 1.54.6 | @red-hat-developer-hub/backstage-plugin-catalog-backend-module-extensions | 1.0.3 | ERROR: rhdh-bsp-ctlg-backend-mod-extensions.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-catalog-backend-module-extensions:bs_1.54.9__1.0.2' does not end with '__1.0.3'; rhdh-bsp-ctlg-backend-mod-extensions.yaml: spec.version '1.0.2' does not match package version '1.0.3' (patch version change) |
| extensions | plugins/extensions | 1.54.6 | @red-hat-developer-hub/backstage-plugin-extensions | 1.0.3 | ERROR: rhdh-bsp-extensions.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-extensions:bs_1.54.9__1.0.2' does not end with '__1.0.3'; rhdh-bsp-extensions.yaml: spec.version '1.0.2' does not match package version '1.0.3' (patch version change) |
| extensions | plugins/extensions-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-extensions-backend | 1.0.3 | ERROR: rhdh-bsp-extensions-backend.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-extensions-backend:bs_1.54.9__1.0.2' does not end with '__1.0.3'; rhdh-bsp-extensions-backend.yaml: spec.version '1.0.2' does not match package version '1.0.3' (patch version change) |
| global-header | plugins/global-header | 1.54.6 | @red-hat-developer-hub/backstage-plugin-global-header | 3.2.1 | OK |
| homepage | plugins/homepage | 1.54.6 | @red-hat-developer-hub/backstage-plugin-homepage | 3.1.0 | OK |
| homepage | plugins/homepage-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-homepage-backend | 0.6.0 | OK |
| intelligent-assistant | plugins/intelligent-assistant | 1.54.6 | @red-hat-developer-hub/backstage-plugin-intelligent-assistant | 5.3.10 | OK |
| intelligent-assistant | plugins/intelligent-assistant-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-intelligent-assistant-backend | 5.3.10 | OK |
| jfrog-artifactory | plugins/jfrog-artifactory | 1.54.7 | @backstage-community/plugin-jfrog-artifactory | 2.0.3 | OK |
| multi-source-security-viewer | plugins/multi-source-security-viewer | 1.54.5 | @backstage-community/plugin-multi-source-security-viewer | 1.0.3 | OK |
| multi-source-security-viewer | plugins/multi-source-security-viewer-backend | 1.54.5 | @backstage-community/plugin-multi-source-security-viewer-backend | 0.7.0 | OK |
| nexus-repository-manager | plugins/nexus-repository-manager | 1.54.7 | @backstage-community/plugin-nexus-repository-manager | 1.27.4 | OK |
| ocm |  |  |  |  | ERROR: could not read .clones/overlay/workspaces/ocm/source.json: ENOENT: no such file or directory, open '.clones/overlay/workspaces/ocm/source.json' |
| orchestrator | plugins/orchestrator | 1.54.6 | @red-hat-developer-hub/backstage-plugin-orchestrator | 6.2.5 | OK |
| orchestrator | plugins/orchestrator-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-orchestrator-backend | 8.13.3 | OK |
| orchestrator | plugins/orchestrator-backend-module-loki | 1.54.6 | @red-hat-developer-hub/backstage-plugin-orchestrator-backend-module-loki | 1.5.2 | OK |
| orchestrator | plugins/orchestrator-form-widgets | 1.54.6 | @red-hat-developer-hub/backstage-plugin-orchestrator-form-widgets | 2.2.2 | OK |
| orchestrator | plugins/scaffolder-backend-module-orchestrator | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scaffolder-backend-module-orchestrator | 1.8.2 | OK |
| quay | plugins/quay | 1.54.7 | @backstage-community/plugin-quay | 1.38.3 | OK |
| quay | plugins/quay-actions | 1.54.7 | @backstage-community/plugin-scaffolder-backend-module-quay | 2.22.1 | OK |
| quay | plugins/quay-backend | 1.54.7 | @backstage-community/plugin-quay-backend | 1.18.1 | OK |
| quickstart | plugins/quickstart | 1.54.6 | @red-hat-developer-hub/backstage-plugin-quickstart | 2.2.0 | OK |
| rbac | plugins/rbac | 1.54.7 | @backstage-community/plugin-rbac | 2.3.6 | OK |
| scorecard | plugins/scorecard | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard | 4.5.2 | OK |
| scorecard | plugins/scorecard-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend | 4.5.2 | OK |
| scorecard | plugins/scorecard-backend-module-github | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-github | 4.5.2 | OK |
| scorecard | plugins/scorecard-backend-module-jira | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-jira | 4.5.2 | OK |
| scorecard | plugins/scorecard-backend-module-openssf | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-openssf | 2.0.4 | OK |
| scorecard | plugins/scorecard-backend-module-dependabot | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-dependabot | 1.1.7 | OK |
| scorecard | plugins/scorecard-backend-module-filecheck | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-filecheck | 1.1.7 | OK |
| scorecard | plugins/scorecard-backend-module-sonarqube | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-sonarqube | 4.5.2 | OK |
| scorecard | plugins/scorecard-backend-module-catalog | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-catalog | 0.1.7 | OK |
| scorecard | plugins/scorecard-backend-module-code-coverage | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-code-coverage | 0.1.7 | OK |
| scorecard | plugins/scorecard-backend-module-dora | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-dora | 0.2.6 | OK |
| servicenow | plugins/servicenow | 1.54.7 | @backstage-community/plugin-servicenow | 1.15.3 | OK |
| servicenow | plugins/servicenow-backend | 1.54.7 | @backstage-community/plugin-servicenow-backend | 1.14.1 | OK |
| tekton | plugins/tekton | 1.54.7 | @backstage-community/plugin-tekton | 4.0.5 | OK |
| theme | plugins/theme | 1.54.6 | @red-hat-developer-hub/backstage-plugin-theme | 1.4.2 | ERROR: red-hat-developer-hub-backstage-plugin-theme.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-theme:bs_1.54.9__1.4.1' does not end with '__1.4.2'; red-hat-developer-hub-backstage-plugin-theme.yaml: spec.version '1.4.1' does not match package version '1.4.2' (patch version change) |
| theme | plugins/qe-theme | 1.54.6 | @red-hat-developer-hub/backstage-plugin-qe-theme | 0.12.0 | OK |
| topology | plugins/topology | 1.54.7 | @backstage-community/plugin-topology | 3.0.7 | OK |
| translations | plugins/translations | 1.54.6 | @red-hat-developer-hub/backstage-plugin-translations | 0.6.0 | OK |
