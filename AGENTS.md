# AceLink development

- Start with `main.py` for API changes and `ace_manager.py` for device behavior. Keep `mock_ace_manager.py` consistent with the API consumed by `webui/`.
- Check which device generation is affected before editing `ace_protocol.py` or `ace2_protocol.py`. Add a representative frame and an invalid or truncated case to the matching test file when changing parsing.
- Install `requirements.txt` in a virtual environment and run `python -m unittest discover -s tests`. For UI changes run `npm ci` and `npm run build` from `webui/`. For deployment changes run `docker compose config --quiet` from the root.
- Use the mock for UI work. Report any physical device checks separately, including the model tested.

- Keep hardware access read-only until the protocol and electrical interface have been verified for that model. Use explicit confirmation and danger styling for overwrites, deletions, unloading and stopping an active dryer.
- Keep connection status in the header and raw diagnostics in Hardware or Logs. Group slot and dryer controls with their presets in Devices.
