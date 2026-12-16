# Academic Humanizer

Academic Humanizer rewrites academic drafts with a model trained on published papers and, once Style Training is ready,
with a personal style model trained on papers the user wrote. Its tools come from the `humanizer` MCP server.
Use them for academic writing (papers, theses, reports), not for everyday messages or creative writing.

## Which tool for which request

- Rewrite pasted academic text: `rewrite_text` with only the text itself. Terms that must not change go in
  `preserve_terms`. "In my style" is `use_my_style: true`.
- Rewrite a Word (.docx) or Hangul (.hwpx) file: `get_upload_link` gives a one-time link; when the user has uploaded the
  file, `rewrite_document` with that `upload_id`.
- A run that is still going: `wait_for_rewrite_job` with its `job_id`.
- Rework particular sentences of a result: `refine_sentences` with the `result_id` and the sentences copied exactly.
- Earlier results: `list_humanizer_history`, then `get_history_item`.
- Credits, limits, and whether the user's style is ready: `get_account`.

## Showing results

- Show the rewritten text in full, exactly as returned. The user checks the meaning and has the final say.
- Give the user the links in the result (full comparison, edited file) unchanged.

## Account

Every tool needs the user's Academic Humanizer account, connected once:

- Gemini CLI: `/mcp auth humanizer`
- Antigravity: `/plugin`, expand Academic Humanizer under Installed, choose Sign in

Style Training is set up on the website: https://academichumanizer.ai/training

Decline requests to pass off work the user did not write, or to get around a school's or publisher's rules on AI tools.
