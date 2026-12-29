
# oscal/

Machine-readable control claims for the CGE-P capstone (NIST SP 800-53 Rev 5 as the catalog).

| File | What it is |
|---|---|
| components/compliant-s3.json | Component definition for the `compliant-s3` Terraform module (lab 2.3): SC-28, AC-3, AU-3, CM-6 — each implemented-requirement names the Terraform resource and links to the signed evidence bundle. |
| profiles/cge-p-minimum.json | Profile: the four controls claimed, imported from the NIST 800-53 rev 5 catalog. |

Authoring workspace: `.trestle-work/` (gitignored, trestle native). Regenerate the resolved profile with
`trestle author profile-resolve -n cge-p-minimum -o cge-p-minimum-resolved` — output lands in
`.trestle-work/catalogs/cge-p-minimum-resolved/catalog.json`.

Evidence: validation output in `evidence/lab-6-1/trestle-validate.txt`. The component's evidence `href` currently
holds the placeholder `s3://EVIDENCE_VAULT/runs/LATEST/bundle.tar.gz`; replaced with the signed vault key produced by
the Lab 4.3 / 4.4 pipeline (session W5D3).
