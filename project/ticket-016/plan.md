# Plan: ticket-016

Close all 3 non-closed `outputSchema` definitions in `profiles/dockuri.json` (`repair_lifecycle_load_and_validate`, `repair_lifecycle_validate_document`, `repair_lifecycle_strict_json_loads`) and add recursive `_assert_closed_schema` plus live `Finding` shape parity tests in `tests/test_dockuri_manifest.py`.
