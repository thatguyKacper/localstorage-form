## Persisting Form Field Values in Local Storage

This pattern uses `localStorage` to remember a form field's value, such as a username, between page loads.

### Data Saving

On form submission, a `FormData` object is created from the form. This object captures the form's current values. The `get()` method is used to retrieve the specific field's value, which is then saved to `localStorage`.

### Data Loading

When the page loads, `localStorage` is checked for a saved value. If a value is found, the form field is populated directly by accessing the form's `elements` property and setting the input's `value`.

**Note:** A `FormData` object is only a snapshot of values at creation; it cannot be used to populate or update the form's fields.