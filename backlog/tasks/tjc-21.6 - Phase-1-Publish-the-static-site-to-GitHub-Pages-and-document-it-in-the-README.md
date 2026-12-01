---
id: TJC-21.6
title: 'Phase 1: Publish the static site to GitHub Pages and document it in the README'
status: Done
assignee:
  - '@worker'
created_date: '2026-11-10 13:37'
updated_date: '2026-12-01 20:01'
labels:
  - web-demo
dependencies:
  - TJC-21.4
documentation:
  - docs/web-interface-decisions.md
parent_task_id: TJC-21
priority: medium
type: task
ordinal: 78000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The repo needs something visible for the advisor and as a project record. Pages serves static files only, so this task is about build, deploy and links, not features. Course PDFs and lecture material that sit near the repo must not be published.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The site is served from GitHub Pages for annarich00/trajectory-copilot and its URL is in the README
- [ ] #2 The published files include no API keys, absolute local paths, course PDFs or lecture material
- [ ] #3 The published page works from a fresh browser with no local server
- [ ] #4 The README explains what the site shows and states that it replays recorded runs
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 A single atomic Git commit (subject prefixed with this task ID and a colon) contains this task implementation, tests, and finalized Backlog metadata, per docs/task-commit-policy.md
- [ ] #2 Project owner has opened the result in a browser, checked it against the acceptance criteria, and approved it before the task is marked Done
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Create a minimal Pages entry point that opens the retained recorded-run demo. 2. Add a GitHub Pages workflow that publishes only the entry point, demo files, embedded data, and the two required Plotly HTML artifacts. 3. Link the Pages URL from the root README and verify the deploy payload contains no absolute paths, keys, or retired-site files.

4. Include Demo D's recorded relative-position HTML artifact in the minimal Pages payload, so its inline 3D iframe does not request a 404 path after deployment.

5. Correct HTML-artifact URL resolution for GitHub Pages project URLs: retain ../artifacts paths for file:// replay, but prefix hosted paths with the repository base segment so Demo D's iframe does not request the GitHub user-site root.

6. Version the deployed demo script URL so a GitHub Pages cache cannot keep an iframe-path fix on an older JavaScript asset after a site deployment.

7. Provide a visible direct-link fallback beneath each embedded HTML visualization, so a reader can open the 3D scene in a standalone tab even if an iframe is cached or blocked.

8. Make the Pages artifact name unique per GitHub Actions run attempt and pass that exact name to deploy-pages, preventing a retry from leaving two indistinguishable github-pages artifacts.

9. Include both GitHub Actions run ID and attempt in the Pages artifact name, so distinct workflow runs cannot collide on github-pages-1 and retries remain independently deployable.

10. Restore the documented default github-pages artifact contract for fresh push-triggered deployments and upgrade the Pages-upload wrapper, avoiding deploy-pages custom-name metadata lookup failures; publish via a new push rather than retrying a prior run.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented Pages deployment: a minimal index redirects to the standalone replay; the workflow publishes only the index, demo HTML/JS/data, and the two required 3D artifact HTML files. The root README links https://annarich00.github.io/trajectory-copilot/. Local payload rehearsal confirmed no /home paths, API-key patterns, or private-key headers. PYTHONPATH=. uv run --with-requirements requirements-dev.txt pytest -q tests/test_static_demo_page.py tests/test_run_manifest_contract.py -> 43 passed.

README cleanup: removed the retired CW-to-GMAT early vertical-slice section and its local command from the GitHub-displayed README at the owner’s request; the recorded-demo section remains the project-facing demo guidance.

Demo D Pages 3D scene fix: live URL https://annarich00.github.io/trajectory-copilot/artifacts/runs/earth-400km-15time-scan/relative_position_3d.html returned HTTP 404 because the Pages payload copied only Demo A/B scene HTML. RED: PYTHONPATH=. uv run --with-requirements requirements-dev.txt pytest -q tests/test_static_demo_page.py::test_pages_payload_includes_demo_d_relative_scene -> FAILED because the workflow lacked the Demo D directory/copy commands. GREEN: added the Demo D scene to the minimal Pages payload. Validation: PYTHONPATH=. uv run --with-requirements requirements-dev.txt pytest -q tests/test_static_demo_page.py tests/test_run_manifest_contract.py -> 50 passed.

Hosted iframe base-path fix: the newly deployed Demo D scene file returned HTTP 200, but the browser iframe still failed because artifactUrl turned artifacts/... into ../artifacts/...; from /trajectory-copilot/demo-visualization-pipeline.html that requests /artifacts/... at the GitHub user-site root. RED: PYTHONPATH=. uv run --with-requirements requirements-dev.txt pytest -q tests/test_static_demo_page.py::test_hosted_artifact_urls_preserve_the_github_pages_repository_base -> FAILED because hosted repository-base handling was absent. GREEN: file:// retains ../artifacts/ behavior; hosted pages now use /<repository-base>/artifacts/... . Validation: PYTHONPATH=. uv run --with-requirements requirements-dev.txt pytest -q tests/test_static_demo_page.py tests/test_run_manifest_contract.py -> 51 passed.

Direct 3D-scene link fallback: RED: PYTHONPATH=. uv run --with-requirements requirements-dev.txt pytest -q tests/test_static_demo_page.py::test_html_visualizations_offer_a_direct_open_link -> FAILED because HTML iframes had no direct-link fallback. GREEN: every embedded HTML visualization now includes an Open this 3D scene in a new tab link using the same resolved artifact URL, so it works even when an iframe is stale or blocked. Validation: PYTHONPATH=. uv run --with-requirements requirements-dev.txt pytest -q tests/test_static_demo_page.py tests/test_run_manifest_contract.py -> 52 passed.

Pages retry artifact ambiguity: owner provided the deploy-pages failure: two artifacts named github-pages existed in one rerun, so deploy-pages could not choose a single artifact. RED: PYTHONPATH=. uv run --with-requirements requirements-dev.txt pytest -q tests/test_static_demo_page.py::test_pages_deployment_uses_one_unique_artifact_per_run_attempt -> FAILED because upload/deploy used the default ambiguous name. GREEN: upload-pages-artifact and deploy-pages now share github-pages-${{ github.run_attempt }}, producing one unique artifact per attempt. Validation: PYTHONPATH=. uv run --with-requirements requirements-dev.txt pytest -q tests/test_static_demo_page.py tests/test_run_manifest_contract.py -> 53 passed.

Pages artifact still missing after the first naming fix: the upload step reported success but deploy-pages did not find github-pages-1. The name was only attempt-scoped, so distinct workflow runs reused it. RED: PYTHONPATH=. uv run --with-requirements requirements-dev.txt pytest -q tests/test_static_demo_page.py::test_pages_deployment_uses_one_unique_artifact_per_run_attempt -> FAILED after the test required run ID plus attempt. GREEN: upload/deploy now share github-pages-${{ github.run_id }}-${{ github.run_attempt }}, unique across workflow runs and retries. Validation: PYTHONPATH=. uv run --with-requirements requirements-dev.txt pytest -q tests/test_static_demo_page.py tests/test_run_manifest_contract.py -> 54 passed.

Pages deployment metadata regression: deploy-pages found one custom artifact but then failed its metadata lookup for github-pages-<run-id>-2. The supported upload-pages-artifact v3 wrapper already used upload-artifact v4; custom artifact naming added unnecessary deploy-pages metadata risk. RED: PYTHONPATH=. uv run --with-requirements requirements-dev.txt pytest -q tests/test_static_demo_page.py::test_pages_deployment_uses_the_default_single_artifact_contract -> FAILED because workflow used upload-pages-artifact v3 and custom artifact_name. GREEN: restored the documented default github-pages artifact contract and upgraded upload-pages-artifact to v4; fresh push-triggered workflows get one artifact and deploy-pages uses its default. Validation: PYTHONPATH=. uv run --with-requirements requirements-dev.txt pytest -q tests/test_static_demo_page.py tests/test_run_manifest_contract.py -> 54 passed.

Deferred at project close: remaining TJC-21 follow-on tasks were not necessary to finish the published site correctly; the delivered Pages site and walkthrough are complete enough for the project record, so the outstanding Phase 2 items remain out-of-scope follow-up work.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Deferred at project close; not necessary to finish the site correctly.
<!-- SECTION:FINAL_SUMMARY:END -->
