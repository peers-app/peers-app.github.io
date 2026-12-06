---
sidebar_position: 3.1
title: Picking from a list (Autocomplete)
---

# Picking from a list: Autocomplete

`Autocomplete` in `@peers-app/peers-ui` is Peers' standard way to pick one item from a list by typing: a task's parent, a job, a contact, a record. `AutocompleteChips` picks several, such as people, tags or groups. Use it instead of building your own search box with arrow keys, so every app picks things the same way and gets the same keys, look and accessibility.

## The basics

```tsx
import { Autocomplete } from "@peers-app/peers-ui";

<Autocomplete
  label="Job"
  value={selectedJob}
  options={jobs}
  getOptionKey={(job) => job.jobId}
  getOptionLabel={(job) => job.name}
  onChange={(job) => selectedJob(job)}
  placeholder="Find a job"
/>;
```

- `value` and `options` take plain values or Peers observables. `onChange` gets the picked item, or `null` when the user clears it.
- Once picked, the item's label shows in the box. Typing searches again. Press Escape or click away to put the pick back.
- A field is optional unless you pass `required`. Optional fields show a clear button (×) by default. Use `clearable` to show or hide it explicitly. In an optional field that allows clearing, erase the label and press Enter or Tab to clear the pick. If you highlight a choice first, either key picks it.
- With local `options`, typing filters labels, ignoring case. `minLength` sets how many characters to type before choices show, and `maxResults` caps them (100 by default).

## Searching as the user types

For a long list, pass `loadOptions(query, signal)` instead of `options`:

```tsx
// A module-level loader for the parent picker.
const loadParents = (query: string, signal: AbortSignal) => searchTasks(query, { signal });

<Autocomplete
  variant="search"
  label="Parent"
  placeholder="Search tasks"
  value={parent}
  loadOptions={loadParents}
  getOptionKey={(task) => task.taskId}
  getOptionLabel={(task) => task.title}
  onChange={setParent}
  minLength={1}
/>
```

Search starts 150 ms after typing stops by default. Set `debounceMs` to change the delay. While searching, the list shows "Loading…". If a search fails, the list shows an error and the field keeps the search text. Press Escape or leave the field to see the current pick again. Clearing the query shows the minimum-length prompt when `minLength` is greater than zero. Keep the loader stable, and key the component by group when your screen switches groups.

`variant="search"` draws a search field: a magnifier at the left and no dropdown chevron. Use it where the user picks by typing from many items. The default, `variant="select"`, is a dropdown field with a chevron that opens the whole list.

## Rows, sections, actions and the empty state

```tsx
import { Autocomplete, HighlightMatch } from "@peers-app/peers-ui";

<Autocomplete
  {...props}
  getOptionSection={(task) => (task.openSubtasks ? "Projects and milestones" : "Other tasks")}
  renderOption={(task, { query }) => (
    <div>
      <HighlightMatch text={task.title} query={query} />
      <div className="small text-body-secondary">{task.path.join(" › ")}</div>
    </div>
  )}
  footer={<button className="btn btn-link btn-sm text-danger p-0" onClick={removeParent}>Remove parent</button>}
  keyHints
  renderEmpty={(query) => <button className="btn btn-sm btn-outline-primary" onClick={() => create(query)}>Create “{query}”</button>}
  maxHeight={360}
/>
```

- `renderOption(option, { active, selected, query })` draws a row. The default row is the label, with the typed words in bold. `HighlightMatch` does that bolding in your own rows.
- `getOptionSection(option)` puts choices under headings. Sections show in the order their first choice arrives, and choices keep your order within them. So rank first, then section.
- `footer` holds your own actions under the list. Clicking one doesn't close the list first.
- `keyHints` shows the keys (↑ ↓ to move, Enter to pick, Esc to close) under the list.
- `renderEmpty(query)` replaces "No matches", for example to offer creating what was typed.
- `maxHeight` caps the list's height in pixels (240 by default). A short window gets less.

If the footer or empty state offers an action such as **Create**, also make that action available from the form. Keyboard users can then reach it after leaving the picker with Tab. You can omit a separate **Remove parent** action from the form when the optional field already supports clearing with Enter or Tab.

## Picking several

```tsx
import { AutocompleteChips } from "@peers-app/peers-ui";

<AutocompleteChips
  label="Share with"
  placeholder="Add people"
  value={people}
  options={contacts}
  getOptionKey={(person) => person.userId}
  getOptionLabel={(person) => person.name}
  onChange={setPeople}
  renderChip={(person) => <><i className="bi-person-fill me-1" />{person.name}</>}
/>;
```

Each picked item is a chip inside the box, with × to remove it. Typing finds more, and items already picked aren't offered again. Backspace in an empty box removes the last chip. `value` is a plain array, in the order the items were picked, and `onChange` gets the new array. It takes the rest of `Autocomplete`'s props: `loadOptions`, sections, `renderOption`, `renderEmpty`, `footer` and so on. `renderChip` draws a chip's content; the label is the default.

To focus either picker from the form, pass an input ref with `inputRef` and call `inputRef.current?.focus()`.

With `loadOptions`, keep the loader stable here too (a module-level function, or one from `useCallback`), so the form's own updates don't restart the user's search.

## Keys

- **Down** opens the list. **Up** and **Down** move through the choices, sections included.
- **Enter** picks the highlighted choice, or the first match when nothing is highlighted.
- **Tab** picks the highlighted choice and moves focus on. With no highlight, it keeps the current pick.
- **Escape** closes the list and puts the pick back.

To clear an optional pick that has a ×, erase its label and press **Enter** or **Tab** without highlighting a choice.

The field is a combobox and the choices appear in a listbox over the page. A scrolling grid or a Peers popover in the same window leaves the choices visible. Picking a choice in a popover keeps the popover open. In an isolated piece, allow enough height inside the frame for the list to open.

## Look

The control uses the host's Bootstrap styles and follows light and dark mode. It looks the same in an isolated screen as in the window. The highlighted choice gets a soft tint and a bar at its left, so the secondary text in its row stays readable.

`Typeahead`, the older search box in peers-ui, still works for packages that use it, but new code should use `Autocomplete`.
