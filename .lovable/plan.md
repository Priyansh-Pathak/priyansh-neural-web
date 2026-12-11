# Profile links and CV update

## User-facing changes
- Replace the GitHub and LinkedIn destinations throughout the portfolio with the exact URLs provided.
- Connect featured project buttons to matching repositories verified on the public profile; do not invent a project URL where no matching repository exists.
- Replace the resume used for viewing and downloading with the newly uploaded CV.

## Technical details
- Keep the existing resume viewer and download flow; update its shared resume target and retain a local public copy as a reliability fallback if the hosted asset does not load in preview.
- Point live GitHub repository activity to the supplied GitHub profile.
- Verify all rendered social/project destinations and load the replacement PDF in the viewer and download path.
