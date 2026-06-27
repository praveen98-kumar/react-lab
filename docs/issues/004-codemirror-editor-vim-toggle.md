# Issue 4: CodeMirror 6 editor with vim toggle

## What to build

Embed CodeMirror 6 into the playground's code editor panel. On mount, seed the editor with the current problem's `starterCode`. Add a toggle button (Normal / Vim) in the editor toolbar that switches keybindings via `@replit/codemirror-vim` (or equivalent).

The editor should sync its content to localStorage on every change (debounced, keyed by problem slug) so that refreshes don't lose the user's work.

## Acceptance criteria

- [ ] CodeMirror 6 mounts in the code editor panel with syntax highlighting for JSX/TSX
- [ ] Editor is pre-filled with the problem's `starterCode`
- [ ] Vim/Normal toggle button exists in the editor toolbar
- [ ] Vim mode works (i/j/k/h navigation, `:w` does nothing harmful, `Esc` returns to normal)
- [ ] Editor content is persisted to localStorage (key: `react-lab-code:{slug}`) on change
- [ ] On return to the same problem, editor restores the persisted code (not starter code)
- [ ] Editor has proper focus styling and matches the app theme

## Blocked by

- Issue 2 (problem content pipeline)
