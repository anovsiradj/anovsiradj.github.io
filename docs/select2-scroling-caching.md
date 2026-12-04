# Select2 v4: Caching & Scroll Behavior Guide

This guide covers standard solutions for managing scroll state, caching paginated AJAX requests, and resolving scroll-lock bugs in **Select2 v4.x**.

---

## 1. Caching Infinite Scroll (AJAX Pagination)

By default, Select2 v4 relies on standard browser HTTP caching (`cache: true`). To prevent redundant network requests in memory when users repeatedly scroll through pages or re-type previous search terms, override the `ajax.transport` method.

### Implementation

```javascript
const select2AjaxCache = {};

\$('#mySelect').select2({
  ajax: {
    url: '/api/items',
    dataType: 'json',
    delay: 250,
    data: function (params) {
      return {
        q: params.term || '',
        page: params.page || 1
      };
    },
    transport: function (params, success, failure) {
      // Create a unique cache key per search term and page number
      const cacheKey = `${params.data.q}_${params.data.page}`;

      if (select2AjaxCache[cacheKey]) {
        success(select2AjaxCache[cacheKey]);
        return;
      }

      const request = .ajax(params);
      \(request.then(function (data) { select2AjaxCache[cacheKey] = data; success(data); });\)request.fail(failure);

      return \$request;
    },
    processResults: function (data, params) {
      params.page = params.page || 1;
      return {
        results: data.items,
        pagination: {
          more: data.has_more // Enables infinite scroll
        }
      };
    }
  }
});
```

### Key Notes
* Clear `select2AjaxCache` manually if underlying data mutates during the user's session.
* Ensure your API response maps items to `{ id, text }` or format them inside `processResults`.

---

## 2. Preserving Dropdown Scroll Position

Select2 v4 resets `.select2-results__options` scroll offset to `0` whenever the dropdown closes or an option is selected in `multiple` mode.

### Single-Select (Restore on Reopen)

```javascript
let cachedScrollTop = 0;

\$('#mySelect')
  .on('select2:closing', function () {
    const results = ('.select2-results__options');
    if (\$results.length) {
      cachedScrollTop = \$results.scrollTop();
    }
  })
  .on('select2:open', function () {
    setTimeout(function () {
      \$('.select2-results__options').scrollTop(cachedScrollTop);
    }, 0);
  });
```

### Multi-Select (Prevent Jump on Selection)

```javascript
let multiScrollTop = 0;

\$('#myMultiSelect')
  .on('select2:open', function () {
    const \$results = \(('.select2-results__options');\)results.on('scroll.preserve', function () {
      multiScrollTop = \$(this).scrollTop();
    });
  })
  .on('select2:select select2:unselect', function () {
    setTimeout(function () {
      \(('.select2-results__options').scrollTop(multiScrollTop); }, 0); }) .on('select2:close', function () {\)('.select2-results__options').off('scroll.preserve');
  });
```

---

## 3. Fixing Parent/Modal Scroll Lock

In Select2 v4, opening a dropdown attaches namespaced scroll listeners (`scroll.select2`) to parent containers and caches scroll positions (`select2-scroll-position`). Inside modals or overflow containers, dynamic height changes can prevent Select2 from unbinding these listeners, freezing page scrolling.

### Recommended Fix: Define `dropdownParent`
Attach the dropdown container directly to the modal or scrollable wrapper instead of `document.body`:

```javascript
\$('#mySelect').select2({
  dropdownParent: \$('#myModal')
});
```

### Fallback Fix: Force Unbind on Close
If layout constraints prevent using `dropdownParent`, manually clear lingering scroll locks when the dropdown closes:

```javascript
\$('#mySelect').on('select2:close', function () {
  \((this).parents().off('scroll.select2');\)(window).off('scroll.select2');
});
```

---

## Troubleshooting Summary

| Issue | Root Cause in v4 | Solution |
| :--- | :--- | :--- |
| Repeated API calls on scroll | No built-in JS memory cache | Custom `ajax.transport` dictionary |
| List jumps to top on click | DOM re-render resets scroll | Cache `scrollTop()` via `select2:*` events |
| Page/Modal stops scrolling | Orphaned `scroll.select2` listener | Set `dropdownParent` or unbind on `select2:close` |
