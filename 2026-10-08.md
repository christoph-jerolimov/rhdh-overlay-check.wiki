## Overlay version check

_Last updated: 2026-10-08T13:15:00Z (automated)_

| Status | Count | % |
| --- | --- | --- |
| ERROR: could not read source.json | 1 | 1.6% |
| ERROR: major version change | 1 | 1.6% |
| ERROR: minor version change | 1 | 1.6% |
| ERROR: patch version change | 16 | 25.4% |
| OK | 44 | 69.8% |
| NOK | 19 | 30.2% |
| Sum | 63 | 100% |

| Overlay workspace | Overlay package folder | Source backstage version | Source package name | Source package version | Status / Error |
| --- | --- | --- | --- | --- | --- |
| acr | plugins/acr | 1.54.7 | @backstage-community/plugin-acr | 1.28.1 | OK |
| adoption-insights | plugins/adoption-insights | 1.54.6 | @red-hat-developer-hub/backstage-plugin-adoption-insights | 1.0.4 | OK |
| adoption-insights | plugins/adoption-insights-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-adoption-insights-backend | 1.0.4 | OK |
| adoption-insights | plugins/analytics-module-adoption-insights | 1.54.6 | @red-hat-developer-hub/backstage-plugin-analytics-module-adoption-insights | 1.0.4 | OK |
| ai-integrations | plugins/catalog-backend-module-model-catalog | 1.54.6 | @red-hat-developer-hub/backstage-plugin-catalog-backend-module-model-catalog | 1.1.0 | OK |
| ai-integrations | plugins/catalog-techdoc-url-reader-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-catalog-techdoc-url-reader-backend | 0.6.3 | OK |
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
| app-defaults | plugins/app-defaults | 1.54.6 | @red-hat-developer-hub/backstage-plugin-app-defaults | 1.11.0 | OK |
| app-defaults | plugins/app-integrations | 1.54.6 | @red-hat-developer-hub/backstage-plugin-app-integrations | 1.1.1 | OK |
| argocd | plugins/argocd | 1.54.7 | @backstage-community/plugin-argocd | 3.1.3 | OK |
| argocd | plugins/argocd-backend | 1.54.7 | @backstage-community/plugin-argocd-backend | 1.7.2 | OK |
| bulk-import | plugins/bulk-import | 1.54.6 | @red-hat-developer-hub/backstage-plugin-bulk-import | 9.1.1 | OK |
| bulk-import | plugins/bulk-import-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-bulk-import-backend | 9.1.1 | OK |
| extensions | plugins/catalog-backend-module-extensions | 1.54.6 | @red-hat-developer-hub/backstage-plugin-catalog-backend-module-extensions | 1.0.1 | OK |
| extensions | plugins/extensions | 1.54.6 | @red-hat-developer-hub/backstage-plugin-extensions | 1.0.1 | OK |
| extensions | plugins/extensions-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-extensions-backend | 1.0.1 | OK |
| global-header | plugins/global-header | 1.54.6 | @red-hat-developer-hub/backstage-plugin-global-header | 3.1.0 | OK |
| homepage | plugins/homepage | 1.54.6 | @red-hat-developer-hub/backstage-plugin-homepage | 3.1.0 | ERROR: red-hat-developer-hub-backstage-plugin-homepage.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-homepage:bs_1.54.9__1.18.0' does not end with '__3.1.0'; red-hat-developer-hub-backstage-plugin-homepage.yaml: spec.version '1.18.0' does not match package version '3.1.0' (major version change) |
| homepage | plugins/homepage-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-homepage-backend | 0.6.0 | ERROR: red-hat-developer-hub-backstage-plugin-homepage-backend.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-homepage-backend:bs_1.54.9__0.5.0' does not end with '__0.6.0'; red-hat-developer-hub-backstage-plugin-homepage-backend.yaml: spec.version '0.5.0' does not match package version '0.6.0' (minor version change) |
| intelligent-assistant | plugins/intelligent-assistant | 1.54.6 | @red-hat-developer-hub/backstage-plugin-intelligent-assistant | 5.3.6 | OK |
| intelligent-assistant | plugins/intelligent-assistant-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-intelligent-assistant-backend | 5.3.6 | OK |
| jfrog-artifactory | plugins/jfrog-artifactory | 1.54.7 | @backstage-community/plugin-jfrog-artifactory | 2.0.3 | OK |
| multi-source-security-viewer | plugins/multi-source-security-viewer | 1.54.5 | @backstage-community/plugin-multi-source-security-viewer | 1.0.3 | OK |
| multi-source-security-viewer | plugins/multi-source-security-viewer-backend | 1.54.5 | @backstage-community/plugin-multi-source-security-viewer-backend | 0.7.0 | OK |
| nexus-repository-manager | plugins/nexus-repository-manager | 1.54.7 | @backstage-community/plugin-nexus-repository-manager | 1.27.4 | OK |
| ocm |  |  |  |  | ERROR: could not read .clones/overlay/workspaces/ocm/source.json: ENOENT: no such file or directory, open '.clones/overlay/workspaces/ocm/source.json' |
| orchestrator | plugins/orchestrator | 1.54.6 | @red-hat-developer-hub/backstage-plugin-orchestrator | 6.2.4 | ERROR: rhdh-bsp-orchestrator.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-orchestrator:bs_1.54.9__6.2.1' does not end with '__6.2.4'; rhdh-bsp-orchestrator.yaml: spec.version '6.2.1' does not match package version '6.2.4' (patch version change) |
| orchestrator | plugins/orchestrator-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-orchestrator-backend | 8.13.2 | ERROR: rhdh-bsp-orchestrator-backend.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-orchestrator-backend:bs_1.54.9__8.13.1' does not end with '__8.13.2'; rhdh-bsp-orchestrator-backend.yaml: spec.version '8.13.1' does not match package version '8.13.2' (patch version change) |
| orchestrator | plugins/orchestrator-backend-module-loki | 1.54.6 | @red-hat-developer-hub/backstage-plugin-orchestrator-backend-module-loki | 1.5.1 | OK |
| orchestrator | plugins/orchestrator-form-widgets | 1.54.6 | @red-hat-developer-hub/backstage-plugin-orchestrator-form-widgets | 2.2.1 | ERROR: rhdh-bsp-orchestrator-form-widgets.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-orchestrator-form-widgets:bs_1.54.9__2.2.0' does not end with '__2.2.1'; rhdh-bsp-orchestrator-form-widgets.yaml: spec.version '2.2.0' does not match package version '2.2.1' (patch version change) |
| orchestrator | plugins/scaffolder-backend-module-orchestrator | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scaffolder-backend-module-orchestrator | 1.8.1 | OK |
| quay | plugins/quay | 1.54.7 | @backstage-community/plugin-quay | 1.38.3 | OK |
| quay | plugins/quay-actions | 1.54.7 | @backstage-community/plugin-scaffolder-backend-module-quay | 2.22.1 | OK |
| quay | plugins/quay-backend | 1.54.7 | @backstage-community/plugin-quay-backend | 1.18.1 | OK |
| quickstart | plugins/quickstart | 1.54.6 | @red-hat-developer-hub/backstage-plugin-quickstart | 2.2.0 | OK |
| rbac | plugins/rbac | 1.54.7 | @backstage-community/plugin-rbac | 2.3.6 | ERROR: backstage-community-plugin-rbac.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/backstage-community-plugin-rbac:bs_1.54.9__2.3.1' does not end with '__2.3.6'; backstage-community-plugin-rbac.yaml: spec.version '2.3.1' does not match package version '2.3.6' (patch version change) |
| scorecard | plugins/scorecard | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard | 4.4.2 | ERROR: rhdh-bsp-scorecard.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-scorecard:bs_1.54.9__4.4.1' does not end with '__4.4.2'; rhdh-bsp-scorecard.yaml: spec.version '4.4.1' does not match package version '4.4.2' (patch version change) |
| scorecard | plugins/scorecard-backend | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend | 4.4.2 | ERROR: rhdh-bsp-scorecard-backend.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-scorecard-backend:bs_1.54.9__4.4.1' does not end with '__4.4.2'; rhdh-bsp-scorecard-backend.yaml: spec.version '4.4.1' does not match package version '4.4.2' (patch version change) |
| scorecard | plugins/scorecard-backend-module-github | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-github | 4.4.2 | ERROR: rhdh-bsp-scorecard-backend-mod-github.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-scorecard-backend-module-github:bs_1.54.9__4.4.1' does not end with '__4.4.2'; rhdh-bsp-scorecard-backend-mod-github.yaml: spec.version '4.4.1' does not match package version '4.4.2' (patch version change) |
| scorecard | plugins/scorecard-backend-module-jira | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-jira | 4.4.2 | ERROR: rhdh-bsp-scorecard-backend-mod-jira.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-scorecard-backend-module-jira:bs_1.54.9__4.4.1' does not end with '__4.4.2'; rhdh-bsp-scorecard-backend-mod-jira.yaml: spec.version '4.4.1' does not match package version '4.4.2' (patch version change) |
| scorecard | plugins/scorecard-backend-module-openssf | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-openssf | 2.0.1 | ERROR: rhdh-bsp-scorecard-backend-mod-openssf.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-scorecard-backend-module-openssf:bs_1.54.9__2.0.0' does not end with '__2.0.1'; rhdh-bsp-scorecard-backend-mod-openssf.yaml: spec.version '2.0.0' does not match package version '2.0.1' (patch version change) |
| scorecard | plugins/scorecard-backend-module-dependabot | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-dependabot | 1.1.4 | ERROR: rhdh-bsp-scorecard-backend-mod-dependabot.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-scorecard-backend-module-dependabot:bs_1.54.9__1.1.3' does not end with '__1.1.4'; rhdh-bsp-scorecard-backend-mod-dependabot.yaml: spec.version '1.1.3' does not match package version '1.1.4' (patch version change) |
| scorecard | plugins/scorecard-backend-module-filecheck | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-filecheck | 1.1.4 | ERROR: rhdh-bsp-scorecard-backend-mod-filecheck.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-scorecard-backend-module-filecheck:bs_1.54.9__1.1.3' does not end with '__1.1.4'; rhdh-bsp-scorecard-backend-mod-filecheck.yaml: spec.version '1.1.3' does not match package version '1.1.4' (patch version change) |
| scorecard | plugins/scorecard-backend-module-sonarqube | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-sonarqube | 4.4.2 | ERROR: rhdh-bsp-scorecard-backend-mod-sonarqube.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-scorecard-backend-module-sonarqube:bs_1.54.9__4.4.1' does not end with '__4.4.2'; rhdh-bsp-scorecard-backend-mod-sonarqube.yaml: spec.version '4.4.1' does not match package version '4.4.2' (patch version change) |
| scorecard | plugins/scorecard-backend-module-catalog | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-catalog | 0.1.4 | ERROR: rhdh-bsp-scorecard-backend-mod-ctlg.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-scorecard-backend-module-catalog:bs_1.54.9__0.1.3' does not end with '__0.1.4'; rhdh-bsp-scorecard-backend-mod-ctlg.yaml: spec.version '0.1.3' does not match package version '0.1.4' (patch version change) |
| scorecard | plugins/scorecard-backend-module-code-coverage | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-code-coverage | 0.1.4 | ERROR: rhdh-bsp-scorecard-backend-mod-code-coverage.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-scorecard-backend-module-code-coverage:bs_1.54.9__0.1.3' does not end with '__0.1.4'; rhdh-bsp-scorecard-backend-mod-code-coverage.yaml: spec.version '0.1.3' does not match package version '0.1.4' (patch version change) |
| scorecard | plugins/scorecard-backend-module-dora | 1.54.6 | @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-dora | 0.2.3 | ERROR: rhdh-bsp-scorecard-backend-mod-dora.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/red-hat-developer-hub-backstage-plugin-scorecard-backend-module-dora:bs_1.54.9__0.2.2' does not end with '__0.2.3'; rhdh-bsp-scorecard-backend-mod-dora.yaml: spec.version '0.2.2' does not match package version '0.2.3' (patch version change) |
| servicenow | plugins/servicenow | 1.54.7 | @backstage-community/plugin-servicenow | 1.15.3 | OK |
| servicenow | plugins/servicenow-backend | 1.54.7 | @backstage-community/plugin-servicenow-backend | 1.14.1 | OK |
| tekton | plugins/tekton | 1.54.7 | @backstage-community/plugin-tekton | 4.0.5 | OK |
| theme | plugins/theme | 1.54.6 | @red-hat-developer-hub/backstage-plugin-theme | 1.4.0 | OK |
| theme | plugins/qe-theme | 1.54.6 | @red-hat-developer-hub/backstage-plugin-qe-theme | 0.12.0 | OK |
| topology | plugins/topology | 1.54.7 | @backstage-community/plugin-topology | 3.0.7 | ERROR: backstage-community-plugin-topology.yaml: spec.dynamicArtifact 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/backstage-community-plugin-topology:bs_1.54.9__3.0.1!backstage-community-plugin-topology' does not end with '__3.0.7'; backstage-community-plugin-topology.yaml: spec.version '3.0.1' does not match package version '3.0.7' (patch version change) |
| translations | plugins/translations | 1.54.6 | @red-hat-developer-hub/backstage-plugin-translations | 0.6.0 | OK |
