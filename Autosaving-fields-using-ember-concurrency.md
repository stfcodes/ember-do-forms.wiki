Most of the time you want a regular form with a submit button, but sometimes you may want to use the autosave UX pattern. You can easily achieve this in `ember-do-forms` by extending the `do-field` component and using it where necessary.

First, create a new component file `app/components/autosaving-field.js`:

```js
import DoField from 'ember-do-forms/components/do-field';
import { task, timeout } from 'ember-concurrency';

const {
  get,
  set
} = Ember;

export default DoField.extend({
  // Optionally set a debounce interval
  debounce: 2000,

  // You can even check if the field has errors
  // by inspecting the `hasErrors` computed property
  autoSaveTask: task(function* (object, propertyName, value) {
    set(object, propertyName, value);
    yield timeout(get(this, 'debounce'));
    yield object.save();
  }).restartable(),

  // Override the original onUpdate action to 
  // use the task instead of the regular setter.
  actions: {
    onUpdate(object, propertyName, value) {
      get(this, 'autoSaveTask').perform(object, propertyName, value);
    }
  }
});
```

Now you can use this field in your forms by specifying the `fieldComponent` option on the form:

```hbs
{{!-- do-fields are now autosaving --}}
{{#do-form model fieldComponent='autosaving-field' as |form|}}
  {{#form.do-field 'fullName' as |field|}}
    {{field.do-label 'Full name'}}
    {{field.do-control}}
  {{/form.do-field}}

  {{!-- Optionally set a shorter debounce interval for this field --}}
  {{#form.do-field 'lastNamePublic' debounce=250 as |field|}}
    {{field.do-label 'Last name public'}}
    {{field.do-control 'checkbox' checked=model.lastNamePublic}}
    {{field.do-hint 'Should your last name be public?'}}
  {{/form.do-field}}
{{/do-form}}
```