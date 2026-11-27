# Agent instructions

## Editing the website

- **Never edit `.html` files directly.** They are generated output.
- Make all content changes in the `.jemdoc` sources (including `MENU.jemdoc`, which supplies the menu for every page, and `ece605/*.jemdoc`).
- Then regenerate the HTML by running, from a Linux/WSL bash shell in the repo root:

  ```bash
  bash refre.sh
  ```

  `refre.sh` compiles every `*.jemdoc` and `ece605/*.jemdoc` with `uv run python jemdoc.py`.
- Commit the edited `.jemdoc` files together with the regenerated `.html` files.
