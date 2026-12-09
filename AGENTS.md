# Development guidelines

- Keep upstream Frappe, ERPNext and BuildSuite source separate; prefer a dedicated custom Frappe app over core patches.
- Preserve upstream license notices and review distribution obligations before release.
- Do not commit credentials, real customer records, database dumps or local runtime state.
- Use synthetic data for development. Validate permissions and financial calculations in backend code.
- Do not provision cloud infrastructure or enable paid APIs without owner approval.
- Record tested dependency revisions and commands; distinguish verified behavior from assumptions.
- First milestone: local installation and workflow evaluation. Do not introduce custom business modules until gaps are documented.
