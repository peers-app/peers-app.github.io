---
sidebar_position: 3.2
title: Screens, lists and controls
---

# Screens, lists and controls

`@peers-app/peers-ui` has the pieces Peers' own screens are built from: a screen header, a search box, list rows, an empty state, a ⋯ menu, a field for naming something new, a segmented control and a confirm button. Use them in your app's screens instead of building your own, so your app looks and behaves like the rest of Peers in light and dark mode, in a window and in an isolated screen.

For picking items from a list by typing, one or several, see [Picking from a list (Autocomplete)](./autocomplete.md).

## A list screen

```tsx
import { EmptyState, ListRow, MenuButton, ScreenHeader, SearchField } from "@peers-app/peers-ui";

function JobsScreen() {
  const [search, setSearch] = useState("");
  const jobs = useJobs(search);
  return (
    <div className="container-xxl p-3">
      <ScreenHeader
        icon="bi-briefcase"
        title="Jobs"
        subtitle="Every job, newest first"
        actions={
          <>
            <button type="button" className="btn btn-outline-primary btn-sm" onClick={newJob}>
              <i className="bi-plus-lg me-1" />
              New job
            </button>
            <MenuButton
              items={[
                { label: "Import from a file…", icon: "bi-upload", onSelect: importJobs },
                "divider",
                { label: "Delete finished jobs", icon: "bi-trash3", danger: true, onSelect: purge },
              ]}
            />
          </>
        }
      />
      <SearchField value={search} onChange={setSearch} placeholder="Search jobs" />
      {jobs.length ? (
        <div className="list-group">
          {jobs.map((job) => (
            <ListRow
              key={job.jobId}
              href={`#jobs/${job.jobId}`}
              icon={<i className="bi-briefcase" />}
              title={job.name}
              description={job.customer}
              badges={<span className="badge peers-fact-badge">{job.status}</span>}
            />
          ))}
        </div>
      ) : (
        <EmptyState icon="bi-briefcase" title={search ? "No matching jobs" : "No jobs yet"}>
          {search ? "Try a different name." : "New job starts one."}
        </EmptyState>
      )}
    </div>
  );
}
```

- **`ScreenHeader`** shows the screen's icon and name, a line saying what's in it, and its actions as buttons on the right. On a narrow screen the buttons wrap below the name. Give a detail screen `back={{ href: "#jobs", label: "Jobs" }}`, or put a `BackLink` above your own header, so people can get back to the list.
- **`SearchField`** filters the list as the user types. It never creates: put **New** in the header.
- **`InlineCreateForm`** is the name field **New** opens below the header. Prefill it with the search text, and close it when the record is made:

  ```tsx
  {creating && (
    <InlineCreateForm
      title="New job"
      initialValue={search}
      onSubmit={async (name) => {
        await createJob(name);
        setCreating(false);
      }}
      onCancel={() => setCreating(false)}
    />
  )}
  ```

  While creation is in progress, the button shows "Create…", Cancel is disabled, and Escape in the name field doesn't close the card (or a popover around it). Escape from another control in the same popover still closes the popover, so if the card shares one with other controls, keep the popover open until `onSubmit` settles. If `onSubmit` throws, the error appears below the field. The user can then correct the name and try again, choose **Cancel**, or press Escape to close the card. `placeholder` and `submitLabel` change "Name" and "Create", for example to "A repository link" and "Add".
- **`ListRow`** is clickable anywhere: its name is a link (`href`) or a button (`onClick`), stretched over the whole row, and the row ends with a chevron. It shows one line of description, cut with an ellipsis if it's longer, and small badges for the item's facts on the right: `badge peers-fact-badge` gives a fact a quiet look that suits light and dark mode. A badge with a `title` shows it as a tooltip on hover (a failed package's error, say); clicking that badge doesn't open the row. Buttons in `actions` stay their own and don't open the row. `monospace` shows the name in a fixed-width font, for ids and variable names. Put rows in a `<div className="list-group">`.
- **`EmptyState`** is what a list shows when it has nothing: an icon, a short title, a line on why or what to do, and an optional button.
- **`MenuButton`** holds a screen's or a row's less common actions behind ⋯. Its menu opens below the button and takes the keyboard while it's open: Up and Down move between commands, Enter picks one, and Escape or a click outside closes it. `danger` shows a command in red. `"divider"` draws a line between groups of commands.

## Choosing between a few values

`SegmentedControl` shows two to four named choices side by side, with one of them on. Use it for a setting with a few values, or to filter a list:

```tsx
<SegmentedControl
  label="Show"
  choices={[
    { value: "open", label: "Open" },
    { value: "done", label: "Done" },
  ]}
  value={filter}
  onChange={setFilter}
/>
```

## Asking before an action that can't be undone

`ConfirmButton` asks in two steps. The first click turns the button into a red "Sure?", and a second click within four seconds runs the action. With the keyboard, press Enter twice. Pressing Escape, moving focus away or waiting puts the original label back.

```tsx
<ConfirmButton onConfirm={() => deleteJob(job.jobId)}>Delete</ConfirmButton>
```

`confirmLabel` changes "Sure?", for example to "Delete 3 jobs?". The button stays disabled until a promise from `onConfirm` settles. Use it instead of `window.confirm`, which an isolated screen can't show. For a command in a `MenuButton`, mark it `danger`, and ask in the screen it opens if the action needs more than a yes.

## Checkboxes and switches

Use Bootstrap's classes and Peers takes care of the look:

- **A switch is for a setting that's on or off**, and it takes effect at once: `<div className="form-check form-switch"><input className="form-check-input" type="checkbox" role="switch" …/></div>`.
- **A checkbox is for picking items**, such as tasks to finish or rows to delete: `<input className="form-check-input" type="checkbox" …/>`. A checkbox is 1rem whatever the text size around it, and an empty one has a darker edge than Bootstrap's, so it shows on a selected row in light or dark mode.
- Selects, number fields and sliders take Bootstrap's `form-select`, `form-control` and `form-range` classes, so they look the same on every system. Don't remove a text field's padding: a squashed field reads as plain text.
- A number with a unit shows the unit: `<div className="input-group"><input className="form-control" type="number" …/><span className="input-group-text">min</span></div>`.
